# redis-images

Images Redis buildées en interne, compatibles avec l'opérateur
[OT-CONTAINER-KIT/redis-operator](https://github.com/OT-CONTAINER-KIT/redis-operator).

## Pourquoi ce dépôt

Le registre amont `quay.io/opstree/redis` est reconstruit une fois par mois et
accuse un retard structurel sur les correctifs Redis. Au 5 août 2026 :

- les patchs du 5 mai 2026 (7.2.14 / 7.4.9 / 8.2.6 / 8.4.3 / 8.6.3, CVE-2026-23479,
  CVE-2026-25243, CVE-2026-23631) n'y étaient toujours pas publiés — trois mois
  après ;
- la release `SECURITY` 7.2.15 du 23 juillet 2026 (use-after-free sur un payload
  stream `RESTORE`, RCE possible) non plus ;
- le tag le plus haut de la branche 7.2 restait `v7.2.13`, daté du 1er mars 2026.

Le même retard vaut pour `quay.io/opstree/redis-sentinel`, ce qui bloque
l'activation de Sentinel sur une version corrigée.

Ce dépôt reprend les Dockerfile et scripts amont **sans les modifier** et les
build à la version de notre choix. L'image reste donc strictement compatible
avec l'opérateur : mêmes `entrypoint.sh`, `setupMasterSlave.sh`, `healthcheck.sh`,
mêmes chemins, même UID 1000.

Seule la version de Redis change (`ARG REDIS_VERSION`), et le registre.

## Images publiées

| Image | Rôle | Remplace |
| --- | --- | --- |
| `ghcr.io/fabriqueit/redis:v7.2.15` | nœuds `RedisReplication` | `quay.io/opstree/redis` |
| `ghcr.io/fabriqueit/redis-sentinel:v7.2.15` | Sentinel (HA / failover) | `quay.io/opstree/redis-sentinel` |

`linux/amd64` uniquement. Pour ajouter arm64, voir la section dédiée.

## Amorçage (à faire une seule fois)

Le dépôt n'est volontairement **pas un fork** : GitHub désactive les workflows
`schedule` dans les dépôts forkés, ce qui tuerait le rebuild hebdomadaire. C'est
un dépôt normal amorcé depuis l'amont, qui reste accessible via le remote
`upstream` pour les resynchronisations.

Une fois le premier push effectué, dans l'interface GitHub :

1. **Settings → Actions → General** : autoriser les workflows.
2. Lancer `build` (onglet Actions → `build` → *Run workflow*).
3. ⚠️ **Rendre les packages publics.** Les packages GHCR sont **privés par
   défaut**, y compris dans un dépôt public. Aller sur chaque package
   (`https://github.com/orgs/fabriqueit/packages`, `redis` puis
   `redis-sentinel`) → *Package settings* → *Change visibility* → **Public**.
   Sans ça, les nœuds Kubernetes ne pourront pas puller sans `imagePullSecret`.

Le point 3 n'est possible qu'**après** le premier build réussi : le package
n'existe pas avant.

## Ajouter une version

Un commit sur `versions.json` suffit — la CI build et publie `redis` et
`redis-sentinel` pour chaque version listée.

```json
{ "redis": ["7.2.15", "7.4.10"] }
```

Ou en ponctuel, sans commit : Actions → `build` → *Run workflow* → renseigner
`["7.2.15"]`.

## Surveillance des versions

Le workflow `version-watch` tourne tous les mardis. Pour chaque version de
`versions.json`, il cherche le dernier correctif publié **dans la même branche
mineure** et ouvre une PR si on est en retard.

Le confinement à la branche mineure est délibéré : passer de 7.2.x à 7.4.x
ferait sauter le format RDB de 11 à 12, ce qui sortirait nos dumps de la lignée
nativement lisible par Valkey. Changer de branche mineure reste une décision
humaine.

La PR étant ouverte avec `GITHUB_TOKEN`, elle ne déclenche pas `build` — GitHub
l'interdit pour éviter les boucles. Le build part au merge sur `main`.

## Se resynchroniser avec l'amont

À faire quand opstree modifie ses scripts (`entrypoint.sh` notamment, dont
l'opérateur dépend) :

```bash
git fetch upstream
git merge upstream/master
```

Les seuls conflits attendus portent sur `.github/workflows/`.

## Ce que fait la CI

1. Build local de l'image (pas de publication).
2. **Smoke test** : `redis-server --version` doit renvoyer exactement la version
   demandée. Garde-fou contre un tarball amont absent ou erroné — sans ça,
   `download.redis.io` renvoyant une page d'erreur produirait silencieusement une
   image `stable`.
3. Test fonctionnel : `PING`, `SET`/`GET`, et vérification que TLS est bien
   compilé (`config get tls-port`).
4. Publication vers GHCR avec SBOM + provenance SLSA.
5. Signature cosign keyless (OIDC, aucune clé à stocker).

Vérification côté client :

```bash
cosign verify ghcr.io/fabriqueit/redis:v7.2.15 \
  --certificate-identity-regexp "^https://github.com/fabriqueit/redis-images/" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Rebuild hebdomadaire

Le cron du lundi reconstruit les images à version de Redis constante, pour
récupérer les correctifs de la base Alpine (openssl, libstdc++…). Les tags sont
écrasés : `v7.2.15` désigne toujours le dernier build. Pour un pinning strict,
référencer le digest affiché dans le résumé du job.

## Ajouter arm64

Les runners arm64 natifs sont gratuits sur les dépôts publics. Dans
`.github/workflows/build.yaml`, remplacer `runs-on: ubuntu-24.04` par une matrice
`[ubuntu-24.04, ubuntu-24.04-arm]` et fusionner les manifestes.

Éviter `platforms: linux/amd64,linux/arm64` avec QEMU : Redis étant compilé
depuis les sources, l'émulation fait passer le build de ~5 min à ~40 min.

## Licence

Dockerfile et scripts proviennent de
[OT-CONTAINER-KIT/redis](https://github.com/OT-CONTAINER-KIT/redis), sous licence
Apache 2.0. Voir `LICENSE` (conservé à l'identique) et `NOTICE` pour la liste des
modifications.
