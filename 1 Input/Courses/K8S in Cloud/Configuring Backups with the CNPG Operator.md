https://cloudnative-pg.io/docs/1.30/backup
https://cloudnative-pg.io/docs/1.30/wal_archiving

WAL archive - Write Ahead Log - story of log of changes to db, that we can reply and restore the db. 
`CNPG` encourage to use `Barman` tool/plugin. It is supported by any Cloud Providers. In our case, we are going to use `Microsoft Azure Blob Storage`. 

In azure resources, we create `Storage Account`. Inside, we create blob container that has actual storage in it. Then we generate `sas` tokens - shared access signature. Then we put it to key vault secrets to access the blob later. Now we created the place were we put the backup.


Now we add/edit manifests with `Balman` plugin
https://cloudnative-pg.io/plugin-barman-cloud/docs/installation/
Check this PR for changes: https://github.com/AzirisDev/mercury-workflows/pull/1


Run forced backup to verify the changes:
```
kubectl cnpg backup -n <namespace> <cluster-name> \  
--method=plugin \  
--plugin-name=barman-cloud.cloudnative-pg.io
```

Also check via `cnpg`:
```
kubectl cnpg status customer1-db
```
It will show the state of the backups.

Links:

202611292139

