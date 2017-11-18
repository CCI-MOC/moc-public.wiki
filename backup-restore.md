Backup process:

    This is a series of cron jobs that back up the etcds, definition files to a remote system.
    It is distributed between the nodes for HA.

    On the etcds the following cron entries were made

        0 22 * * * etcdctl backup --data-dir /var/lib/etcd/ --backup-dir /admin/etcd.bak; cp /var/lib/etcd/member/snap/db /admin/etcd.bak/member/snap/db; tar -zcf /admin/e001.tgz /admin/ex.bak; rm -rf /admin/etcd.bak

    On the masters collect all of the files with the following cron entries for each node:

        30 22 * * * scp node@node1:/etc/oirgin/node/node-config.yaml /admin/backup/node1/node-config.yaml;\
                    scp node@node1:/var/spool/cron/root /admin/backup/node1/root_cron
