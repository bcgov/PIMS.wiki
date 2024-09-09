In August 2024, the original build of PIMS, which used React, .NET, and MS SQL Server, was replaced.

For the purposes of clarity, this version of PIMS will be referred to as **Old PIMS**.

The modern version will be referred to as **New PIMS**.

This page contains the relevant documentation needed to run this original build.

# Agency Bulk Transfer Process

$\color{#ff0505}\textsf{{This issue solved in New PIMS with the Bulk Upload feature starting with release v03.00.00}}$

Presently there is no built in process for transferring all properties from one agency to another.
Manually a user with the **SRES** role (which includes the `admin-properties` claim) can modify each properties owning agency, but obviously with a bulk change this would take too much time.
The most efficient method is to create a database migration.
To do this follow these steps.

If you are using a Windows OS, you can use the `make` scripts in the root of the solution.

Generate a new database migration for the next appropriate version (i.e. `01.09.01`).

```bash
make db-add n={version number}
```

Add the appropriate folders for this migration to place your SQL scripts.

```bash
mkdir backend/dal/Migrations/{version number}/Up/PostUp
mkdir backend/dal/Migrations/{version number}/Down/PostDown
```

Add your SQL scripts for **Up** (upgrade) and **Down** (rollback).
The **Up** script will transfer all properties from the current agency to the appropriate agency.
The **Down** scripts will rollback your change and move the properties back to the original agency (if appropriate).

```bash
touch backend/dal/Migrations/{version number}/Up/PostUp/01-PropertyTransfer.sql
touch backend/dal/Migrations/{version number}/Down/PostDown/01-PropertyTransfer.sql
```

Update the **Up** script to contain the following.
Determine the original Agency `Code` and the Agency `Code` that the properties will be transferred to.

> Ideally there would be no open projects, however if there are you will need to transfer these to the new agency as well.

```sql
declare @fromAgencyId int = (select [Id] from dbo.[Agencies] where [Code] = '{current Agency Code}')
declare @toAgencyId int = (select [Id] from dbo.[Agencies] where [Code] = '{To Agency Code}')

-- Transfer parcels to new agency.
update dbo.[Parcels]
set [AgencyId] = @toAgencyId
where [AgencyId] = @fromAgencyId

-- Transfer buildings to new agency.
update dbo.[Buildings]
set [AgencyId] = @toAgencyId
where [AgencyId] = @fromAgencyId
```

The rollback script is simply an inverse.
Only add a rollback if the state of the solution must return to what it was before the update.

```sql
declare @fromAgencyId int = (select [Id] from dbo.[Agencies] where [Code] = '{current Agency Code}')
declare @toAgencyId int = (select [Id] from dbo.[Agencies] where [Code] = '{original Agency Code}')

-- Transfer parcels to original agency.
update dbo.[Parcels]
set [AgencyId] = @toAgencyId
where [AgencyId] = @fromAgencyId

-- Transfer buildings to original agency.
update dbo.[Buildings]
set [AgencyId] = @toAgencyId
where [AgencyId] = @fromAgencyId
```

# API & Database

The API uses a Entity Framework Core as the ORM to communicate with the data-source. Currently it is configured and coded to use an MS-SQL database.

- [Database Documentation](Database)
- [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/)
- [Entity Provider - MS-SQL](https://docs.microsoft.com/en-us/ef/core/providers/sql-server/?tabs=dotnet-core-cli)
- [Docker Hub - MS-SQL](https://hub.docker.com/_/microsoft-mssql-server)

## Database Initialization

When the API starts it will attempt to setup and configure the database based on the connection string set above, if the environment is not _Production_ (i.e. _Development_).

It is possible with some changes to use a different type of database.

Refer to the CLI documentation [here](https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet).

## Database Migration Management

The database is setup and configured through Entity Framework Code-First processes. To use the Entity Framework CLI you will need to:

- Install the **.NET SDK version** (download links below), 

- Install **dotnet-ef tool** and,

- Optionally, add a `connectionstrings.json` configuration file in the `/backend/dal` folder 

- Optionally, the connection string can be provided in a `.env` file in the same folder with the format:

  ```
  ConnectionStrings__PIMS=Server=<localhost or host.docker.internal>,<port>;User ID=sa;Database=<database name>
  ```

**NOTES** 

* All `dotnet ef ` commands must be run from the `/backend/dal` directory.
* Please do not commit the `connectionstrings.json` file to source code. It is likely to contain secret information that should not be shared. By default `.gitignore` will exclude it.
* To help `dotnet ef` find the correct database connection, you will need to select one of the following configuration options, but no single one is required:
  1. *connectionstrings.json*
  2. *connectionstrings.*`Environment`*.json*. For example,  *connectionstrings*.***Development***.*json*
  3. *.env* file
  4. Environment variables

### Install the .NET SDK

> [download .NET Core SDK - 3.0](https://dotnet.microsoft.com/download/dotnet-core/3.0)
>
> [download .NET Core SDK - 3.1](https://dotnet.microsoft.com/download/dotnet-core/3.1)

### Install the `dotnet-ef` CLI

```bash
dotnet tool install --global dotnet-ef
```

You may create a *connectionstrings.json* configuration file within the `/backend/dal` project, or a `.env` file to contain this information. You can also create one for each environment by creating a file with the naming convention *connectionstrings.*`Environment`*.json*. 

Enter the following information into the file;

```json
{
  "ConnectionStrings": {
    "PIMS": "Server=<localhost or host.docker.internal>,<port>;User ID=sa;Database=<database name>"
  }
}
```

The default `port` for MS-SQL is 1433, but set it to the same value used in the `docker-compose.yaml` configuration file.
The `database name` should be the same value used in the database `.env` file.

### Entity Framework CLI Information

`dotnet ef` must be installed as a global or local tool. Most developers will install `dotnet ef` as a global tool with the following command:

Use bash, CMD.exe or PowerShell for specific version:

```bash
dotnet tool update --global dotnet-ef --version 3.1.0
```

or for latest version use (works also for reinstallation):

```bash
dotnet tool update --global dotnet-ef
```

Set the environment path so that the tool is executable.

For **Linux** and **macOS**, add a line to your shell's configuration:

```bash
export PATH="$PATH:$HOME/.dotnet/tools/"
```

For **Windows**:

You need to add `%USERPROFILE%\.dotnet\tools` to the `PATH`.

### Useful Commands

*Make sure you have a properly configured `connectionstrings.json` or `.env` file in the `/backend/dal`folder.*

To kill your database and start over;

```bash
dotnet ef database drop --force
dotnet ef database update
```

The following example creates a SQL script for the Initial migration;

```bash
dotnet ef migrations script 0 Initial
```

**IMPORTANT** - In order for initial seeding and post migration SQL scripts to run, the first migration must be named **Initial** (case-sensitive)

The following example creates SQL scripts for all migrations after the Initial migration;

```bash
dotnet ef migrations script 20180904195021_Initial
```


### Creating New Database Migrations

To add a new database code migration do the following;

In your command terminal, cd to the root folder and type the following where `[name]` is the name of the migration or version number that you want to create:

```bash
make db-add n=[name]
```
This command will then create 2 new files, a "[name].Designer.cs" and a "[name].cs" as well as a modified "PimsContextModelSnapshot.cs" file. You can most likely discard the changes to the modified "PimsContextModelSnapshot.cs" file, unless you had made some structural changes to one of the models of the database which would be reflected in that file.

Then add the appropriate folders for this migration to place your SQL scripts, by using the following folder structure where {name} is the same "version number" you had used in the previous step:

```bash
mkdir backend/dal/Migrations/{name}/Up/PostUp
mkdir backend/dal/Migrations/{name}/Down/PostDown
```

```diff
-**Note: the folders Up/PostUp & Down/PostDown are case sensitive and need to be in "Pascal Case" format.**
```

Finally, add your SQL script for **Up** (upgrade) and **Down** (for rollback scripts if needed). **If the need to revert the database to the previous state is not necessary such as updating records that contained incorrect data, then there is no need to create the "Down/PostDown" folders.** 
The naming convention for your SQL scripts generally start with 01-{TableName.sql} as a database migration may contain more than one script and will run in sequential order. 
```diff
-Please see /backend/dal/Migrations for the history of all migrations done or you can look in the database table called "__EFMigrationsHistory". 
-If your "__EFMigrationsHistory" database table is not up to date with the latest migration version/s just run "make db-update".
```

You can then test your "migration" by running the command:

```bash
make db-update
```
"make db-update" will run any migration/s on your local machine if it detects that the table "__EFMigrationsHistory" is out of date and does not contain the "version number" or name of the migration that you had created.

In the case you need to rollback your migration because it didn't work you can use this command:

```bash
make db-rollback n={name or version number} to rollback your database to a specific version
```

```diff
-**Note: All these make db commands actually call a dotnet ef database specific function which you can also see in the main Makefile in the root PIMS directory. 
```

Also for reference is the CLI documentation [here](https://learn.microsoft.com/en-us/ef/core/cli/dotnet)


*On a side note, the auto-generated file "[name].cs" will enable running SQL scripts during migration, for either complex database changes, or seed data.*

```csharp
using System;
using Microsoft.EntityFrameworkCore.Migrations;
// Add this using statement.
using Pims.Api.Helpers.Migrations;

namespace Pims.Api.Migrations
{
    // Inherit from SeedMigration
    public partial class Initial : SeedMigration
    {
        protected override void Up (MigrationBuilder migrationBuilder)
        {
            // Add the PreDeploy action.
            PreDeploy (migrationBuilder);
            ...
            // If required for complex db changes you can add additional ScriptDeploy(...).
            // ScriptDeploy("{this.DefaultMigrationsPath}/{this.Version}/some/path");
            ...
            // Add the PostDeploy action.
            PostDeploy (migrationBuilder);
        }
    }
}
```

### Adding custom SQL scripts

Any SQL scripts that you want to run as part of a migration must be additionally included as build content in the project file.

- Edit the `Pims.Dal.csproj` file and;
- Add the `<Content>` location with a `<CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>` (see below example). 

**NOTE** - By default all `*.sql` files within the `/backend/dal/Migrations` folder will be included in the project as Content.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>
  ...
  <ItemGroup>
    <Content Include="Migrations\**\*.sql">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
  </ItemGroup>
</Project>
```
## MS SQL Server

The PIMS solution currently uses a Microsoft SQL Server hosted within a Linux container.
This database provides the primary data storage for the API and contains all Property information.

## Platform

<img src="./images/logo-mssql.svg" width="50" style="float:left">

**Microsoft SQL Server** 2022

## Table of Contents
- [Additional Links](#additional-links)
- [Architectural Design](#architectural-design)
- [OpenShift Container Memory Consumption](#openshift-container-memory-consumption)
- [Disaster Recovery](#disaster-recovery)
- [Enterprise Relational Diagram](#enterprise-relational-diagram)
- [Primary Tables](#primary-tables)
- [List Tables](#list-tables)
- [Connecting to OpenShift Database](#connecting-to-openshift-database)

## Additional Links

- [SQL Server 2019](https://www.microsoft.com/en-ca/sql-server/sql-server-2019)
- [MSSQL - Linux 2019](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-release-notes-2019?view=sql-server-ver15)
- [MSSQL - Redhat v15](https://docs.microsoft.com/en-us/sql/linux/quickstart-install-connect-red-hat?view=sql-server-ver15)
- [MSSQL - Linux v15](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-setup?view=sql-server-ver15)
- [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16)
- [Docker Image](https://hub.docker.com/_/microsoft-mssql-server)

## Architectural Design

The primary purpose of this datasource is to maintain an inventory of properties (Parcels, Buildings and Projects).
User roles and claims are managed by keycloak, but are also contained within this datasource.
There are also a number of supporting lists to support the front-end application user experience.
MS SQL Server **Enterprise** edition is being used (this requires a license).

### OpenShift Container Memory Consumption

It has been discovered that under load MS SQL Server will run out of memory within a container that has less than **6 GB** maximum memory.
A container is configured with a minimum and maximum memory setting.
The minimum can be as low as you want it (i.e. 100 MB).
The maximum however must be 6 GB or more.
Presently MS SQL Server doesn't require more than 1 GB of memory, even under load, but for some reason it still requires the **6 GB** being available.

### Disaster Recovery

The database is backed up daily by a **cron** job service provided by a pod running in each namespace/environment (dev, test, prod).
This service is fully configurable and also provides a way to adhoc backup, verify and restore.

| Link                                                                                                    | Description                                                                |
| ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| [DevOps configuration](https://github.com/bcgov/PIMS/blob/dev/openshift/4.0/templates/backup/README.md) | How to configure database backup for each environment                      |
| [Container image](https://github.com/BCDevOps/backup-container)                                         | Detailed information about the database backup container and configuration |
| [Disaster Recovery](https://github.com/bcgov/PIMS/wiki/Disaster-Recovery)                               | How to use the database backup and recovery scripts                        |

### Enterprise Relational Diagram

![image](https://github.com/bcgov/PIMS/assets/80914899/ceb5a695-8c2d-4af3-b25f-10ba639bb691)


## Object Information


As the current primary purpose of the PIMS DB is to manage inventory of properties, the structure revolves around the the two property objects **Parcels** and **Buildings**.
A Parcel object represents land, and it can contain many Building objects.
Additionally the DB provides a structure to support properties being owned by an **Agency**, so that the appropriate **Users** have authority to manage it.

Most objects will also include tracking columns to identify when it was created or updated and who created and updated it.
Additionally objects will natively provide optimistic concurrency enforcement, which will ensure data is not overwritten in a multi-user concurrent solution.

### Primary Tables

The following are the primary objects;

| Object                 | Description                                                              |
| ---------------------- | ------------------------------------------------------------------------ |
| Parcels                | Land inventory                                                           |
| Buildings              | Building inventory                                                       |
| Projects               | Project inventory (disposal, aquisition)                                 |
| Users                  | Users accounts within PIMS                                               |
| Roles                  | Roles that authorize abilities within PIMS                               |
| Agencies               | A ministry, crown corporation or entity that owns properties             |
| Addresses              | A physical address to a location                                         |
| Workflows              | Light workflow engine provide a way to control the lifecycle of projects |
| Notification Templates | Manage notification templates that are used for sending email            |
| Notification Queue     | A queue containing all notifications that have been generated            |

### List Tables

The following provide a way to manage lists or collections within the solution;

| Object                    | Description                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------- |
| PropertyTypes             | List of property types [land \| building]                                                          |
| PropertyClassifications   | List of property classifications                                                                   |
| Cities                    | List of cities                                                                                     |
| Provinces                 | List of provinces                                                                                  |
| BuildingConstructionTypes | List of building construction types                                                                |
| BuildingPredominateUses   | List of building predominate uses                                                                  |
| BuildingOccupantTypes     | List of building occupant types                                                                    |
| TierLevels                | List of project tier levels for projects                                                           |
| Project Status            | List of project status that represent stages a project will go through                             |
| Project Risks             | List of project risks                                                                              |
| Tasks                     | List of tasks to complete a process or stage. These are associated to project status and workflows |

## Connecting to OpenShift Database

```JSON
"Last Editied By": "Brady Mitchell"
"Date": "May 9th, 2023"
```

1. Download [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16) if you haven't already.
2. In OpenShift, copy login command from the account dropdown in the top right corner of the dashboard.
3. In a terminal with oc CLI tool installed, paste and run the login command.
4. Be sure to use the namespace you want to connect to, such as production by executing `oc project 354028-prod`.
5. In OpenShift, Workloads > Pods (in the namespace you wish to use), find the database pod and save its name for the next command.
6. In terminal, execute `oc port-forward <name-of-db-pod> 22220:1433`. `22220` can be any number, it is the port on your machine to map to the `1433` port of the pod in OpenShift.
7. In SQL Server Management Studio, in the Object Explorer on the left, click on Connect > Database Engine.
8. Set the Server Name to `127.0.0.1,22220`.
9. Copy the username and password from OpenShift, Workloads > Secrets > pims-database.
10. Connect!

# Data Access Layer (DAL)

The Data Access Layer (DAL) is a .Net Core 3.1 library that provides access to the datasource.  It is the only way to acces the database.

It provides access through the design pattern of Services.  Each service provides functions which can interact with objects within the datasource.

The DAL enforces authentication and authorization accross all functions to ensure users only have access and abilities that match their claims.

The following services are supported;

| Name                  | Description                             |
| --------------------- | --------------------------------------- |
| User                  | User activation, Manage Access Requests |
| Lookup                | Various lists and select options        |
| Property              | Search for properties                   |
| Building              | Building CRUD                           |
| Parcel                | Parcel CRUD                             |
| Project               | Project CRUD                            |
| Workflow              | Fetch project workflows                 |
| Project Status        | Fetch project status                    |
| Task                  | Fetch project tasks                     |
| Project Notification  | Fetch project notifications             |
| Notification Template | Fetch notification templates            |
| Notification Queue    | Access notification queue               |

Additionally there are the following admin services;

| Name                       | Description                        |
| -------------------------- | ---------------------------------- |
| Agency                     | Manage agencies                    |
| User                       | Manage users                       |
| Role                       | Manage roles                       |
| Claim                      | Manage claims                      |
| Address                    | Address CRUD                       |
| City                       | Manage cities                      |
| Province                   | Manage provinces                   |
| Property Classification    | Manage property classifications    |
| Property Type              | Manage property types              |
| Building Construction Type | Manage building construction types |
| Building Predominate Use   | Manage building predominate uses   |
| Project Risk               | Manage project risks               |
| Project Status             | Manage project status              |
| Tier Level                 | Manage project tier levels         |
| Workflow                   | Manage Light Workflow Engine       |

