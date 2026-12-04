# Changelog

## 1.2.2
- Added value `ilias.sessionLifetime` (default `1800` seconds), which sets how long an idle session stays valid

## 1.2.1
- ILIAS image updated to 11.6 (contains security fixes)
- MariaDB image updated to 12.3.4 (contains security fixes)
- Added value `mariadb.autoUpgrade` (default `true`), which upgrades the MariaDB system tables automatically after a change of the MariaDB major or minor version
- An empty `lost+found` in the `ilias-public` volume is removed at each start, because the ILIAS 11.6 setup aborts next to it

## 1.2.0
- Moved `ilserver` into the `ilias` pod as a second container, so the shared volumes no longer need a pod affinity between `ilias` and `ilserver` that delayed rescheduling, only `ilias-cron` still follows `ilias`. NetworkPolicies or monitoring that select the `<release>-ilserver` pods must select the `ilias` pod instead

## 1.1.9
- Fixed a cron run stuck in `Pending` blocking all later runs without notice: each run now ends after `cron.activeDeadlineSeconds`

## 1.1.8
- Fixed pods failing to write to new volumes that belong to root, such as cloud block storage: every pod now sets `fsGroup`. On existing installations, the first start after the upgrade changes the group of all files on the volumes once, which takes a while on large volumes
- Fixed `ilias`, `ilias-cron` and `ilias-ilserver` landing on different nodes, where they can't share their ReadWriteOnce volumes: a required pod affinity now keeps them on the same node

## 1.1.7
- Added optional value `hostUsers` to run all pods in their own Linux user namespace

## 1.1.6
- ILIAS image updated to 11.5 (contains security fixes)

## 1.1.5
- Added optional Apache `mod_remoteip` support to enable ILIAS to see the real client IP behind a reverse proxy

## 1.1.4
- Chart README added (`chart/README.md`), so it ships with the package
- Artifact Hub integration added: `artifacthub-repo.yml` and `Chart.yaml` annotations added
- `values.schema.json` added for validation and Artifact Hub's parameter docs

## 1.1.3
- `secret.yaml`: fixed Flux drift-correction failing after a manual credential rotation

## 1.1.2
- `cron.user`/`cron.clientId` values added — `run-jobs` login and client ID are now configurable instead of hardcoded to `root`/`default`

## 1.1.1
- `ilias-cron`: `successfulJobsHistoryLimit`/`failedJobsHistoryLimit` reduced from 3 to 1

## 1.1.0
- Restricted-PSA-compatible `securityContext` for all containers and init containers
- `ilias-cron` now deployed via Kubernetes `CronJob` resource

## 1.0.0
- Initial public release of the chart
