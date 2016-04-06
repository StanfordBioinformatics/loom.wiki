This is another proposal to separate client and server settings. Specifically, server settings should be stored by the server, and all the client should know is 1) how to start the server if it doesn't exist, and 2) how to reach the server if it already exists.

Assumptions for gcloud:

- The user has authenticated with `gcloud auth login`.
- `gcloud config list` returns an account, project, and zone.
- The default name of the Loom master VM in each Google Cloud project is 'loom-master'.

### Starting a local server

First, use `loom server set` to specify server type:

    loom server set local

This writes the following to ~/.loom/server.ini:

    [server]
    type = local
    ip = 127.0.0.1
    port = 8000

Then, use `loom server start` to bring up the server. This checks ~/.loom/server.ini, sees that the type is local, and runs gunicorn and loomdaemon on the local machine.

`loom server stop` also checks ~/.loom/server.ini, sees that the type is local, and stops the gunicorn and loomdaemon processes.

### Starting a gcloud server

First, use `loom server set` to specify the server type:

    loom server set gcloud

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
    port = 8000
    ```

Once we have a ~/.loom/server.ini, we can use the `loom server start` and `loom server stop` commands to start and stop it:

    loom server start

If ip is NOT_CREATED, use Ansible to create a new instance named 'loom-master', install Loom, configure it as a gcloud master, start it, and write the external IP to ~/.loom/server.ini.

If there is an IP and running Loom instance there (HTTP status request is ok), do nothing.

If there is an IP and matching instance, use Ansible to start the instance and run `loom server start` on the instance.

Otherwise, run `loom server set` for the user, prompting to ask whether they want a local or gcloud server, followed by `loom server start`.

    loom server start --type local
    loom server start --type gcloud

These are shorthand for `loom server set local` followed by `loom server start`, or `loom server set gcloud` followed by `loom server start` (respectively).

    loom server stop

This will stop the instance, which also stops billing for the instance's compute time.

### Initializing a server

The first time a Loom server is started, all of its settings need to be defined and stored. For the most part, these depend on whether the server is local or gcloud. Settings fall into these categories:

1. Predefined defaults, but user customization allowed (e.g., location of webserver logfiles)
2. Determined at runtime, but user customization allowed (e.g., project ID)
3. Cannot be automatically set, and must be provided by user (e.g., storage bucket)

Initializing a Loom server can only be done once, to prevent components from getting out of sync. (For example, changing the storage location while workflows are running could lead to an invalid state.) No matter how many times a server is stopped and started, only the settings it was given on creation will apply.

Running `loom server start` will initialize the server using default settings based on whether it's local or gcloud. The user will be prompted for settings that cannot be determined or predefined.

    loom server start --settings server_creation_settings.ini

This will start a server using default settings, overriding them with the ones in the provided .ini file. If all required settings are provided, no interactive prompts will occur. This is considered advanced usage. No template is provided, and no file is stored in ~/.loom. This is to prevent the misconception that the .ini file will be read and applied to the server each time it is started. If a server has already been initialized, and a user tries to use the --settings flag, they will get an error.

To summarize the settings files:
- ~/.loom/server.ini is read every time `loom server` is called, to tell the client where to find the server
- the first time a server is created, an .ini file can be provided using the --settings flag to specify required settings and override default settings

### Creating, starting, and initializing a server in one command

    loom server start --type gcloud --settings server_creation_settings.ini

Assuming that server_creation_settings.ini contains all required settings, this will result in no prompts.

### Deleting a server

    loom server delete

If server.ini is set to local, this will stop the server and delete the server's settings, returning it to an uninitialized state. The next time a local server is started, it will need to be initialized.

If server.ini is set to gcloud, this will delete the GCE instance specified in server.ini. Of course, this should come with lots of warnings. In particular, any log files and databases stored on the instance should be backed up to cloud storage beforehand.