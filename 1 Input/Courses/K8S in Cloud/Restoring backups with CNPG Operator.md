Imagine somehow your entire database is gone from the cluster. BUT we already have backup in cloud in `Microsoft Azure Blob Storage`. We can use it and deploy the database with fully restored database.

#### Yaml file changes

We go to `database.yaml`:
- change the name of the database cluster -> should not be clashed?
- replace `initdb` to this:
```
bootstrap:
	recovery:
		database: app
		owner: app
		# refers to externalClusters 'name'
		source: source
		secret:
			name: customer1-db-credentials
  

externalClusters:
	- name: source
	plugin:
		name: barman-cloud.cloudnative-pg.io
		parameters:
			barmanObjectName: customer1-objectstore
			# refers the server name in Azure Blob Storage
			serverName: customer1-db
```
- change name and cluster name in spec to `scheduled-backup.yaml`
- go to `configmap` and change `DB_POSTGRESDB_HOST` to corresponding service name of db like `customer1-db2-rw.customer1.svc.cluster.local`
- `kubectl rollout restart deployment customer1-n8n`

**the `bootstrap` section only matters at the moment the cluster is created.** After CNPG initializes the cluster, it ignores `bootstrap` completely. Leaving `recovery` in the YAML won't re-restore anything or break anything on the running cluster. So most teams don't rush to remove it.
Links:

202611301350

