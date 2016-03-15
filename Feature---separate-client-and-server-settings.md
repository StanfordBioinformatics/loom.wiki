# Current mechanisms for handling settings

Currently a single file, '.loom/settings.json' controls behavior of both the client and the server. For the client, each time it is called, it retrieves the URL of the server and may use other settings as well, such as file root. Currently the client never retrieves settings from the server. For the server, when it is launched it reads settings from the file and passes them to the Loom server and daemon. These settings are held in memory only, not recorded to the database. There is no mechanism to change settings while the server is running.

A worker, meanwhile, uses an entirely different strategy. When it is started, it receives the master URL and a run ID as input arguments. It then queries the server to get settings, some of which are specific to that run ID. 

# Proposed strategy for handling settings

In the running state, the authoritative version of settings should be in the server's database. The client should have a bare minimum of settings required to connect to the server, and retrieve all other settings needed from the server at the time the settings are needed. The worker should continue its current strategy of retrieving settings from the server. The server should allow settings to be updated real time as much as possible--e.g. to change default directories.

# Use cases

## Use case 1: On server startup, the user wishes to apply defaults for running a server locally

    loom server start local

This will:

1. Start a local server with default settings
2. Create a ~/.loom/client_settings.json file with client settings

## Use case 2: On server startup, the user wishes to apply defaults for running a server on google cloud

    loom server start google-cloud-platform

This will

1. Prompt user for project and any special settings needed
2. Launch a Google VM as Loom host
3. Start a loom server on the VM with default settings
4. Start a web server on the host
5. Create a ~/.loom/client_settings.json file with client settings

## Use case 3: On server startup, the user wishes to apply custom settings

    loom server start --settings my_settings.json

The behavior is controlled by the settings file provided.

## Use case 4: A server is running, and several different people want to connect with a remote client

A user with access goes to the browser and sends invitations by email. If Loom is configured for email, it sends an email directly. Otherwise it provides text for the user to send to a newly invited user. The text includes an account activation link. On the account activation page, the user finds instructions to download client settings and instructions to place them in ~/.loom/. New user receives email, clicks activation link, downloads settings, installs and runs Loom client.

## Use case 5. A user wants to stop the server when it is not in use and bring it up again when needed. The database should persist.


5. A user wants to migrate a server to a new host and preserve old settings and connect to the same database
6. A user wants to migrate the database to a new host
