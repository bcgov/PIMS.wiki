# Development

Development is currently supported through the use of Docker containers, and or local development with VS Code and Visual Studio 2019. Although any IDE that supports the languages should work.

### 1) Install Git
If you don't already have Git installed, install it now.  
[Git] - Make sure option for Git Bash is selected if on Windows.  
<br />

### 2) Fork and Clone
Fork and clone the repository. Start by forking the repository from [https://github.com/bcgov/PIMS](https://github.com/bcgov/PIMS). Run the following command in Git Bash (recommended for Windows) or Command Line. If using Docker, ensure you are using a local (not network) drive.
```
# Replace [username] with your GitHub username.
git clone https://github.com/bcgov/[username]PIMS.git
```  
Change into the pims directory ```cd pims``` 
<br />

### 3) Install Applications
Install the following applications  

- [VS Code]
- [Docker Desktop] - If installing for the first time, unselect WSL 2 option in the installer.
- [.NET Core SDK]
- [EF CLI] - Skip the step that says to run ```dotnet add package Microsoft.EntityFrameworkCore.Design```
  - Install **SDK 5.0.408**, **ASP.NET Core Runtime 5.0.17**, and **.NET Runtime 5.0.17**
<br />

### Windows Only
- [Chocolatey] - Read installation instructions under "Install with PowerShell.exe" Run PowerShell as Administrator.
- Install **make** with command 
```
choco install make --version=4.3
``` 
Here is the [Make Installation Instructions] for reference.
You need to update your PATH for make. The documentation is out of date and only has instructions for Windows 7.  
#### Update PATH for make in Windows 10
-	Use Windows search bar and search for “Edit system environment variables”.
-	Click on the “Environment variables” button.
-	Select “Path” from the list under “System variables”.
-	Click “Edit”, then “New”.
- Paste the following
```
C:\ProgramData\chocolatey\lib\make\bin
```
- Save and close tabs.
<br />

### MacOS Only (will not work on M1)
- [Homebrew]
- Install **coreutils** with command
```
brew install coreutils
```
<br />

### 4) Install dotnet-ef
Install dotnet-ef
```
dotnet tool install --global dotnet-ef --version 5.0.6
```
<br />

### 5) Generate Environment Files
Generate the env files with the following command. You will be prompted for multiple usernames. Do Not set this as "admin", your first name is a good choice.  
After generating the files, you may edit the randomly generated password (it's used in multiple ```.env``` files).
```
./scripts/gen-env-files.sh
```  
<br />

### 6) Change Env Variable
Open the ```auth/keycloak/.env``` file and change ```PROXY_ADDRESS_FORWARDING``` to ```false```.  
<br />

### 7) Configure Docker
Configure Docker Desktop  
    - General > "Use WSL 2 based engine": needs to be unchecked.  
    - Resources > Advanced: ensure memory is 6 GB or greater.  
    - Resources > File Sharing: add path to PIMS. Ex: ```c:\pims```.  
    - Click "Apply & Restart".  
  
   **If you have issues trying to unselect WSL 2**, you may have to uninstall Docker Desktop, reinstall it and unselect the WSL 2 option in the installer.  
<br />

### 8) Build Keycloak Server
Build and run the keycloak container.  
```
docker-compose up -d keycloak
```  
Wait a few minutes for the containers to start up. Once the keycloak conatiner starts logging output you should be able to open the Admin Console in the browser. You may have to restart the container for this to work (in Docker Desktop, in the containers tab, stop, then start the keycloak container).  
[Open KeyCloak in Browser] (```localhost:8080```)  

Login to the Keycloak Administration Console with your username and password (found in ```/auth/keycloak/.env```). 

In Keycloak: Configure > Clients > pims-service-account > Credentials > copy Secret and update the following ```.env``` files with the client secret.  
  - **/backend/api/.env** - ```Keycloak__ServiceAccount__Secret={client secret}```  
  - **/tools/keycloak/sync/.env** - ```Auth__Keycloak__Secret={client secret}```  
  - **/tools/import/.env** - ```Auth__Keycloak__Secret={client secret}```  
<br />

### 9) Seed Database Data
**Seed Data** - You will need to request a JSON file (```properties-todds.json```) from someone on the development team. Once you have obtained this file, create a directory named ```Data``` inside of ```tools/import```, and place the file inside this new directory.
```
. 
├── tools
|   └── import  
|       └── Data
|           └── properties-todds.json
```
<br />

### 10) Setup Application
Use **make** to set up the rest of the containers and seed the data. 
```
make setup
```  
This should output a summary before finishing. If it hangs for too long and won't finish, re-try the command.  

Or if you want to do this manually...  
```
docker-compose build --no-cache
docker-compose up -d
cd ./backend/dal
dotnet ef database update
cd ../../tools/keycloak/sync
dotnet run
cd ../../import
dotnet run
cd ../../
```
<br />

### 11) Final Step
Restart the application  
```
make restart
```
If the app crashes, try the command again.  
It will take the app a few minutes to load. The app container console will display when the server has started.  
[Open Application in Browser] (```localhost:3000```)  
If the app is stuck on the loading animation, refresh the page.  

Login with any of the following 4 usernames and the password "```password```".  
Usernames: ```admin```, ```rem```, ```sres```, or ```sresfm```.  

If everything is working correctly, you should see colourful blips on the map that represent properties.  

If you do not see anything on the map and get the following error message, the data did not get seeded or can not be retrieved. You may have missed a step, not allocated enough memory in Docker settings, placed the json file in the incorrect directory, or had your ```make setup``` command fail to seed. The first thing you should try is stopping the containers with ```make stop```, then ```make setup``` or ```make db-seed```, then ```make restart```.  
```Request failed with status code 500: An error occured while fetching properties in inventory.```  

To stop the application, run ```make stop```.  
To restart the application, run ```make restart```.  
To start the application, run ```make start```.  

For git developer workflow instructions, see [Git Workflow].  

## Make Scripts

To simplify development once the initial setup is complete, you can use the `make` commands. 

```bash
make help
```

| Command       | Description                                                         |
| ------------- | ------------------------------------------------------------------- |
| setup         | Setup local container environment, initialize keycloak and database |
| build         | Builds the local containers                                         |
| up            | Runs the local containers                                           |
| stop          | Stops the local containers                                          |
| down          | Stops the local containers and removes them                         |
| restart       | Restart local docker environment                                    |
| refresh       | Recreates local docker environment                                  |
| clean         | Removes local containers, images, volumes, etc                      |
| npm-clean     | Removes local containers, images, volumes for frontend              |
| npm-refresh   | Cleans and rebuilds the frontend to handle npm changes              |
| db-migrations | Display a list of the database migrations                           |
| db-add        | Create and add a new database migration (n={migration})             |
| db-update     | Update the database with the latest migration                       |
| db-rollback   | Rollback the specified database migration (n={migration})           |
| db-remove     | Remove the last database migration files                            |
| db-clean      | Re-creates an empty docker database - ready for seeding             |
| db-refresh    | Refreshes the docker database                                       |
| db-drop       | Drop the database                                                   |
| db-seed       | Imports a JSON file of properties into PIMS                         |
| keycloak-sync | Syncs accounts with Keycloak and PIMS                               |
| server-run    | Starts local server containers                                      |
| client-test   | Runs the client tests in a container                                |
| server-test   | Runs the server tests in a container                                |
| convert       | Convert Excel files to JSON                                         |

[//]: # (Link References)
[VS Code]: https://code.visualstudio.com/download
[Docker Desktop]: https://www.docker.com/get-started/
[Git]: https://git-scm.com/downloads
[.NET Core SDK]: https://dotnet.microsoft.com/en-us/download/dotnet/5.0
[EF CLI]: https://docs.microsoft.com/en-us/ef/core/cli/dotnet
[Chocolatey]: https://docs.chocolatey.org/en-us/choco/setup
[Make Installation Instructions]: https://stat545.com/make-windows.html
[Homebrew]: https://brew.sh/
[Open KeyCloak in Browser]: https://localhost:8080
[Open Application in Browser]: https://localhost:3000
[Git Workflow]: https://github.com/bcgov/PIMS/wiki/GitHub-Workflow
