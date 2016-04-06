This is another proposal to separate client and server settings. Specifically, server settings should be stored by the server, and all the client should know is 1) how to start the server if it doesn't exist, and 2) how to reach the server if it already exists.

Assumptions for gcloud:

- The user has authenticated with `gcloud auth login`.
- `gcloud config list` returns an account, project, and zone.
- The default name of the Loom master VM in each Google Cloud project is 'loom-master'.

### Starting a local server

First, use `loom config` to specify server type:

    loom config local

This writes the following to ~/.loom/server.ini:

    [server]
    type = local
    ip = 127.0.0.1
    port = 8000

Then, use `loom server start` to bring up the server. This checks ~/.loom/server.ini, sees that the type is local, and runs gunicorn and loomdaemon on the local machine.

`loom server stop` also checks ~/.loom/server.ini, sees that the type is local, and stops the gunicorn and loomdaemon processes.

### Starting a gcloud server

First, use `loom config` to specify the server type:

    loom config gcloud

This checks for a loom master server in the following order of precedence:

1. ~/.loom/server.ini
2. An instance named 'loom-master' in the current project (running or stopped)

More specifically:

- If server.ini exists, and the type is gcloud, the gcloud API is queried for an instance whose external IP matches the one specified in server.ini:
    - If there is a match, do nothing.
    - If there is no matching instance, warn the user. They can either edit the server.ini to point to an instance, or delete it.
- If server.ini doesn't exist, or the type is not gcloud, the loom client looks for an instance named 'loom-master' in the current project:
  - If there is a match, its external IP and "type = gcloud" are written to ~/.loom/server.ini.
  - If not, the following is written to ~/.loom/server.ini:

    ```
    [server]
    type = gcloud
    ip = NOT_CREATED
    port = NOT_CREATED
    ```

Once we have a ~/.loom/server.ini, we can use the `loom server` commands to start and stop it:

    loom server start

If ip is NOT_CREATED, use Ansible to create a new instance named 'loom-master', install Loom, configure it as a gcloud master, start it, and write the external IP to ~/.loom/server.ini.

If there is an IP and running Loom instance there (HTTP status request is ok), do nothing.

If there is an IP and matching instance, use Ansible to start the instance and run `loom server start` on the instance.

Otherwise, warn the user that they need to run `loom config` first.

    loom server stop

This will stop the instance, which also stops billing for the instance's compute time.

### Initializing a server

The first time the Loom server is started, it will be in an uninitialized state. It won't accept workflows or data objects yet. Initializing a Loom server can be done only once, and writes settings to its database.

To initialize the server with default settings based on type (local or gcloud):

    loom server init

To initialize the server using custom settings:

    loom server init settings.ini

### Deleting a server

To delete the instance that a Loom server is running or stopped on:

    loom server delete

This will delete the GCE instance using Ansible. Of course, this should come with lots of warnings. In particular, any log files and databases stored on the instance should be backed up to cloud storage beforehand.