## How to Upgrade

### Backup the postgresql database on Railway

Follow the instructions located [here](https://blog.railway.com/p/postgre-backup).

### Perform the Upgrade

Log into Railway and navigate to the BAAA Mailing List dashboard and click on the "listmonk" service.

![railway_dashboard_services](https://github.com/user-attachments/assets/0021636e-7517-4252-bb90-930fde257ac3)

Redeploy the listmonk service by clicking Deployments > Menu on latest deployment > Redeploy

![railway_redeploy](https://github.com/user-attachments/assets/1db1d86b-bb8c-41f1-84ae-ec5cb11ff8cc)

Once the service has been redeployed, checkout [listmonk.mst-ka.org](https://listmonk.mst-ka.org) to make sure everything is functioning properly.

### If things went wrong
You can restore the database by following [these instructions](https://blog.railway.com/p/postgre-backup#restoring-your-database-backup).