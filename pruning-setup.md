UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

References:
1) https://docs.openshift.com/container-platform/3.5/admin_guide/pruning_resources.html#pruning-images
2) https://docs.openshift.com/container-platform/3.5/admin_guide/pruning_resources.html#pruning-builds
3) https://docs.openshift.com/container-platform/3.5/admin_guide/pruning_resources.html#pruning-deployments

OpenShift has a project that will schedule containers to run at specified intervals, so in the future, this can be done completely within OpenShift.

For now, the simplest way to do this is using cron to schedule some pruning jobs.

cron on m-1
0 0-23/2 * * *  oadm prune builds --orphans --keep-complete=5 --keep-failed=1 --keep-younger-than=60m --confirm
0 1-23/2 * * *  oadm prune deployments --orphans --keep-complete=5 --keep-failed=1 --keep-younger-than=60m --confirm

cron on m-2
0 1-23/2 * * *  oadm prune builds --orphans --keep-complete=5 --keep-failed=1 --keep-younger-than=60m --confirm
0 0-23/2 * * *  oadm prune deployments --orphans --keep-complete=5 --keep-failed=1 --keep-younger-than=60m --confirm

Pruning images is a bit more complex, so It will done by hand the first few times (after we start using the system).