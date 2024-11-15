# Database Disaster Recovery

# OUT OF DATE. DO NOT REFER TO THIS PAGE.

Database backups are configured to be created daily.
The database backup pod also provides a way through scripts to perform adhoc backup, verification and restore functions.

## Usage

Access to the database pod can be achieved either through the UI [OpenShift](https://console.pathfinder.gov.bc.ca:8443/console/projects) or the OC CLI.
Both will allow you to perform all functions available.

### Web UI

To use the web UI, login into OpenShift.
Select the namespace (dev, test, prod) that you want to interact with.
Find the backup pod and click the **Terminal** tab.
At this point you will be able to interact with the backup script [SSH information below](#SSH).

### OC CLI

To use the OC CLI, get an access token.
This can be done through the web UI, by clicking your user name, and then clicking the "Copy Login Command".
Now paste the login command into a termainal window.

```bash
oc login https://console.pathfinder.gov.bc.ca:8443 --token={access token}
```

Change the namespace that you are in to the appropriate one (example below is prod).

```bash
oc project jcxjin-prod
```

Get the pod name of the database backup container.

```bash
oc get pods
```

Copy the pod name of the `backup-mssql` container.

```bash
oc rsh {pod name}
```

### SSH

You are now SSH'd into the database backup pod container.

#### Backup Script Help

For help using the database backup script type the following command.

```bash
./backup.sh -h
```

#### Adhoc Backup

To run an adhoc backup of the database use the following command.
More information related to backup options can be read [here](https://github.com/BCDevOps/backup-container#using-the-backup-script)

```bash
./backup.sh -1
```

#### Adhoc Restore

To run an adhoc restore of a database use the following command.
This will restore the most recent backup.
Syntax for the command can be read in the before mentioned help, and [here](https://github.com/BCDevOps/backup-container#using-the-backup-script).

You can find the connection information by looking at the **Resource/Config Maps** in OpenShift.
Look at the **backup-conf** Config Map.
This information is also found within source code - [here](https://github.com/bcgov/PIMS/blob/dev/openshift/3.11/templates/backup/backup.conf)

```bash
./backup.sh -r mssql=pims-database:1433/pims
```

You can also specify a specific backup to restore with the `-f {backup name}` parameter.

```bash
./backup.sh -r mssql=pims-database:1433/pims -f {backup name/path}
```
