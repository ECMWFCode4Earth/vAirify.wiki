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



### Configuring database 
#### LIQUIBASE
#### run seed


## Deploy Changes
* run github action to create new image
* run deploy script


