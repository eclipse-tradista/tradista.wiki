To start working on Eclipse Tradista, first fork the repo https://github.com/eclipse-tradista/tradista and clone it.

Ensure to have a JDK version 24 (or higher).

Tradista is a maven project.

To build it, go to the **_tradista-parent_** project then:

* **(Only once)** Run `mvn validate` to ensure that all needed dependencies are added to your local repository. 

* Then run `mvn clean install` to build Tradista.
	
	
To setup a local environment, you will have to setup the database and the application server.

# 1. The database

Last Tradista version is using Apache Derby 10.17.1.0.
Download Derby binaries archive file from there: https://dlcdn.apache.org//db/derby/db-derby-10.17.1.0/db-derby-10.17.1.0-bin.zip and unzip it locally. 

Define the environment variable `DERBY_HOME`, it should point to the local installation of Apache Derby.

The scripts mentioned in this section are located in the _**tradista-db-setup**_ project.

## 1. a. Launch the database

The database can be launched using _startTradistaDB.bat_ (or _startTradistaDB.sh_ on Linux). 

## 1. b. Create the Tradista tables

The tables can be created using _createTradistaTables.bat_ (or _createTradistaTables.sh_ on Linux)

## 1. c. **(Optional)** Insert dummy data

Dummy data can be inserted in the database using _insertData.bat_ (or _insertData.sh_ on Linux).

# 2. The server

Last Tradista version uses WildFly 36.0.1.
Download WildFly binaries archive file from there: https://github.com/wildfly/wildfly/releases/download/36.0.1.Final/wildfly-36.0.1.Final.zip and unzip it locally.

Define the environment variable `WILDFLY_HOME`, it should point to the local installation of WildFly.

The scripts mentioned in this section are located in the **_tradista-wildfly-setup_** project.

## 2. a. Launch the server

The server can be launched using _startTradistaServer.bat_ (or _startTradistaServer.sh_ on Linux)

## 2. b. Setup the server

**(Only once)** Run _setupTradistaServer.bat_ (or _setupTradistaServer.sh_ on Linux) to setup the server. This script will copy the needed global modules and configure the application server.

You are done. At this stage, you have set up everything needed to run Tradista locally. Let's see now the build and deployment commands to work on Tradista.

# Build & deploy Tradista

As indicated earlier, Tradista is a maven project and running `mvn clean install` on the _**tradista-parent**_ project will build the whole project.
This command will create the 6 following ears: _tradista-app.ear_, _tradista-transfer-app.ear_, _tradista-position-app.ear_, _tradista-marketdata-app.ear_, _tradista-message-app.ear_, _tradista-importer-app.ear_.

These ears, once created, can be deployed on the Wildfly server using this script : _deployTradistaApps.bat_ (or _deployTradistaApps.sh_ on Linux).

Notes:

The above instructions are IDE-agnostic, this said you may want to build & deploy using your favorite IDE. 
For example, the Eclipse Tradista project uses Eclipse IDE with its built-in Maven support (m2e) and the JBoss Tools plugin for WildFly support.

# Log into Tradista

When both the database and the server are up (with all 6 applications deployed), you can log into Tradista.

There are two clients: a web one, that can be accessed from there: http://localhost:8080/web and a JavaFX one that can be started using _startTradistaClient.bat_ (or _startTradistaClient.sh_ on Linux) from the **_tradista-client_** project.

If you have imported the dummy data in database, you can use _test/test_ as login/password to log into Tradista, otherwise a user will have to be created in the database (see _insertData.txt_ in the **_tradista-db-setup_** project for examples).

# Recap of the prerequisites

Apache Derby 10.17.0.1: https://dlcdn.apache.org//db/derby/db-derby-10.17.1.0/db-derby-10.17.1.0-bin.zip

WildFly 36.0.1: https://github.com/wildfly/wildfly/releases/download/36.0.1.Final/wildfly-36.0.1.Final.zip 

Java 24 (or higher): https://adoptium.net/fr/temurin/releases?version=24

Maven 3: https://maven.apache.org/download.cgi 

Environment variables : `DERBY_HOME` and `WIDLFLY_HOME` to be set

Tradista version in _tradista-version.txt_ (**_tradista-scripts-common_** project). The version is used by several scripts.

# Coding guidelines:

## Formatting

Eclipse Formatter is used on the projet.

## Code quality

Static code analysis is performed using SonarLint with the standard default rules.