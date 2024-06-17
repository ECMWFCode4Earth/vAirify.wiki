## New Environment
### Requirements/Dependencies

#### Install Docker
Follow instructions [here](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)

#### Liquibase
Liquibase is a tool that allows for easy creation and updating of databases via some chargelog files. It can automatically migrate a database to the latest version.

To install liquibase, copy across and run the `install_liquibase.sh` script found in `deployment/database`

This will also install the dependencies required to install liquibase to work with mongoDb if required
* Java
* cUrl
* mongoDb plugins

#### Python
Run the following commands to install python
```
sudo apt update && sudo apt upgrade
sudo apt install python3-pip
sudo apt install python3-venv
```
### Run deploy script
Create directory
`mkdir /usr/config/`

Run the github action `deploy`
ssh on to the server and run in `/usr/config`

```
sudo docker compose stop
sudo docker compose up db -d
```

The mongo database should now be running in a container

### Configuring database 
#### Run Liquibase
Copy liquibase directory found at `deployment/database`

Create file `liquibase.properties` and add url property

i.e. `url: mongodb://localhost:27017/air_quality_dashboard_db`

Run `liquibase update --changelog-file master_changelog.xml`

#### Run seed script
Copy from `deployment/database` to the server the files
```
add_cities_to_locations.py
CAMS_locations_V1.csv
seed_database_locations.sh
```
Run the `seed_database_locations.sh` shell script

### Run everything
in `/usr/config` run to start the remaining services

```
sudo docker compose up -d
```

## Deploy Changes
When a change has been made to one of the services and it needs deploying to server run the following github actions 

* run the relavant github action to create new image of updated service
* run deploy github action


