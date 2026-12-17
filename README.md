# Meeting 15 · Helm releases and rollback

The [Helm workflow](.github/workflows/helm-lab.yml) installs the [course chart](helm/tasks-app) in a disposable kind cluster and verifies the release after upgrades and rollback.

[Verified release history and diff](https://github.com/dansak19/tasks-app-m15-Danylo-Sakovskyi/actions/runs/49901254756) · [Small profile](helm/tasks-app/values-small.yaml) · [All workshop results](https://github.com/dansak19/task-app-Danylo-Sakovskyi/blob/main/DEMO.md)

## Release history

| Revision | Change | Result |
| --- | --- | --- |
| 1 | Installed `tasks-app` with the default values | Both services became ready. |
| 2 | Set the API replica count to two | The deployment reached two ready replicas. |
| 3 | Requested the unavailable `v2` image | The upgrade timed out after 45 seconds. |
| 4 | Rolled back to revision 2 | Helm recorded the recovery as a new revision. |
| 5 | Enabled autoscaling | The chart rendered an HPA and omitted the fixed API replica count. |
| 6 | Applied `values-small.yaml` | Both services ran with one ready replica and reduced CPU and memory settings. |

## Comparing the small release with the defaults

The final comparison used the default [values](helm/tasks-app/values.yaml) against the live small release.

```bash
helm template tasks-app helm/tasks-app | kubectl diff -f -
```

Helm returned 0 and kubectl returned 1, indicating a valid diff. Applying the defaults would raise each replica count from one to three and increase resource requests and limits. The comparison left revision 6 in place until the lab cluster was removed.

The starting chart comes from the [course template](https://github.com/kubino148/tasks-app-reference). The [original setup guide](https://github.com/dansak19/tasks-app-m15-Danylo-Sakovskyi/blob/main/README.md) is available on main.
