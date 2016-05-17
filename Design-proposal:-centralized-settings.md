This is another proposal to separate client and server settings. Specifically, server settings should be stored by the server, and all the client should know is 1) how to start the server if it doesn't exist, and 2) how to reach the server if it already exists.

Assumptions for gcloud:

- The user has authenticated with `gcloud auth login`.
- `gcloud config list` returns an account, project, and zone.
- The default name of the Loom master VM in each Google Cloud project is 'loom-master'.

### Creating and starting a server

    loom server create local
    loom server create gcloud

This is actually shorthand for `loom server set (local | gcloud)`, followed by `loom server create`, which starts a server for the first time. Default settings will be used unless the user passes a settings file to override them.

### Stopping and starting a server

    loom server stop
    loom server start 

Stopping a gcloud server also stops the instance, which stops billing for the instance's compute time.

### Deleting a server

    loom server delete

If server.ini is set to local, this will stop the server and delete the server's settings, returning it to an uncreated state. The next time a local server is started, it will need to be created.

If server.ini is set to gcloud, this will delete the GCE instance specified in server.ini. Of course, this should come with lots of warnings. In particular, any settings, log files, and databases stored on the instance should be backed up to cloud storage beforehand.

After the server has been successfully deleted, `~/.loom/server.ini` is also deleted. This is to prevent it from containing old instance names that are no longer valid.

## Advanced usage

The above commands should be all an average user needs to know. The sections below describe additional commands and underlying design considerations.

### Configuring the client to manage a local server

    loom server set local

This writes the following to `~/.loom/server.ini`:

    [server]
    type = local

Subsequently, `loom server create` and `loom server start` will check `~/.loom/server.ini`, see that the type is local, and run gunicorn and loomdaemon on the local machine.

`loom server stop` also checks `~/.loom/server.ini`, sees that the type is local, and stops the gunicorn and loomdaemon processes.

### Configuring the client to manage a gcloud server

First, use `loom server set` to specify the server type:

    loom server set gcloud

This overwrites `~/.loom/server.ini` with the following:

    ```
    [server]
    type = gcloud
    name = loom-master
    ```

Users can also specify an instance name to manage:

    loom server set gcloud --name bob-loom-master

This overwrites `~/.loom/server.ini` with the following:

    ```
    [server]
    type = gcloud
    name = bob-loom-master
    ```

Once we have a `~/.loom/server.ini`, we can use the `loom server create`, `start`, `stop`, and `delete` commands to manage it:

    loom server create

This uses Ansible to create an instance named after the `name` setting in `server.ini`. It will also install Loom, configure it as a gcloud master, and start it. Running this on a server that already exists is an error.

    loom server start

This uses Ansible to start the instance and run `loom server start` on the instance. Running this on a server that doesn't exist is an error.

    loom server stop

This uses Ansible to stop the instance.

    loom server delete

This uses Ansible to delete the instance. There should be plenty of warnings and confirmations.

### Server creation settings

When a Loom server is created, all of its settings need to be defined and stored. For the most part, these depend on whether the server is local or gcloud. Settings fall into these categories:

1. Predefined defaults, but user customization allowed (e.g., location of webserver logfiles)
2. Determined at runtime, but user customization allowed (e.g., project ID)
3. Cannot be automatically set, and must be provided by user (e.g., storage bucket)

Creating a Loom server can only be done once, to prevent components from getting out of sync. (For example, changing the storage location while workflows are running could lead to an invalid state.) No matter how many times a server is stopped and started, only the settings it was given on creation will apply.

    loom server create (local | gcloud) --settings settings.ini

This will run `loom server set (local | gcloud)`, then `loom server create --settings settings.ini`, which will create and start a server using default local or gcloud settings, overriding them with the ones in the provided .ini file.

This is considered advanced usage. No template is provided, and no file is stored in `~/.loom`. This is to prevent the misconception that the .ini file will be read and applied to the server each time it is started. 

To summarize the settings files:
- `~/.loom/server.ini` is read every time `loom server` is called, to tell the client where to find the server.
- The first time a server is created, an .ini file can be provided using `loom create (local | gcloud) --settings` to override default settings.

### Implementation

As suggested in the 12-factor app guidelines, we will use environment variables to store config settings whenever possible: http://12factor.net/config

However, secrets such as API keys and database passwords should be stored more securely. This is because it is easy to accidentally leak environment variables, such as in log files or debug output. GCP does not have a key management solution yet, so we will use a third-party solution such as Hashicorp Vault or Keywhiz. 

Additionally, environment variables do not persist between reboots. If the server instance is restarted, it will lose all of the config that was stored in environment variables. A possible workaround is to add config settings to `/etc/environment` for system-wide variables or `~/.profile` for user-specific variables.

So the flow of settings from the client to the server would look like this:

1. User writes desired config settings to `server_creation_settings.ini`
2. User runs `loom server create (local | gcloud) --settings server_creation_settings.ini`
3. Local or gcloud defaults are overridden with settings found in `server_creation_settings.ini`
4. If required settings (with no defaults) are not provided, provide an error message and stop
5. Environment variables are set on localhost or gcloud server instance, and written to `/etc/environment` or `~/.profile` for persistence
6. Secrets are written to an encrypted vault, and the vault key is also set as an environment variable and written to `etc/environment` or `~/.profile`
7. `loom server start` is called on localhost or gcloud server instance
8. Django and the Loom settings manager both get their settings from the environment and from the encrypted vault
9. All other Loom components get their settings from the settings manager

### Suggestions

- Provide feedback if user tries to start a gcloud server but not logged in or project not set
- Allow naming master instance in server.ini
- IP's of gcloud instances can change. Perhaps better to use instance name instead.