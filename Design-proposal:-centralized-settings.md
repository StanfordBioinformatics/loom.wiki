This is another proposal to separate client and server settings. Specifically, server settings should be stored by the server, and all the client should know is 1) how to start the server if it doesn't exist, and 2) how to reach the server if it already exists.

Assumptions for gcloud:

- The user has set up Ansible credentials and dynamic inventory, with a `gce.ini` and `pkey.pem`, following these instructions: http://docs.ansible.com/ansible/guide_gce.html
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

After the server has been successfully deleted, `~/.loom/server.ini` is also deleted. This is to prevent it from containing old instance names or IP's that are no longer valid.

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

    [server]
    type = gcloud
    name = loom-master
    ip = xxx.xxx.xxx.xxx

Users can also specify an instance name to manage:

    loom server set gcloud --name bob-loom-master

This overwrites `~/.loom/server.ini` with the following:

    [server]
    type = gcloud
    name = bob-loom-master
    ip = xxx.xxx.xxx.xxx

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
2. No reasonable default value exists, and must be provided by user (e.g., storage bucket)

To override default settings when creating a server:

    loom server create (local | gcloud) --settings settings.ini

This will run `loom server set (local | gcloud)`, then `loom server create --settings settings.ini`, which will create and start a server using default local or gcloud settings, overriding them with the ones in the provided .ini file.

### Implementation

To summarize the settings files:
- `~/.loom/server.ini` is written and read by `loom server`, to tell the client where to find the server.
- `loom/client/default_settings.ini` contains default settings for the different server types, and is not intended to be edited by users.
- The first time a server is created, an .ini file can be provided using `loom create (local | gcloud) --settings` to override default settings.
- Once defaults are read and overridden with user-provided settings, `~/.loom/deploy_settings.ini` is created. This file is passed to the server (whether gcloud or local), and contained settings are set as environment variables every time the server starts.

### Settings workflow

1. User writes desired config settings to `settings.ini`
2. User runs `loom server create (local | gcloud) --settings settings.ini`
3. Local or gcloud defaults are read from the appropriate section in `default_settings.ini`, but overridden with settings found in user-provided `settings.ini`
4. If required settings are still undefined, provide an error message and stop
5. Settings that will be used for deploying the server are saved as `~/.loom/deploy_settings.ini`
6. If server is gcloud, upload `deploy_settings.ini` to the server
7. `loom server start` is called on localhost or gcloud server instance
8. Settings are read from `deploy_settings.ini` and set as environment variables
9. Django and the Loom server get their settings from the environment
10. All other Loom components query the server for settings

### Settings and security

As suggested in the 12-factor app guidelines, we will use environment variables to store config settings whenever possible: http://12factor.net/config

However, secrets such as API keys and database passwords should be stored more securely. This is because it is easy to accidentally leak environment variables, such as in log files or debug output. GCP does not have a key management solution yet, so we will use a third-party solution such as Hashicorp Vault or Keywhiz. 

Additionally, environment variables do not persist between reboots. If the server instance is restarted, it will lose all of the config that was stored in environment variables. Thus, we should store settings in a file on disk, and load them prior to starting the server.

### Suggestions

- Cache IP in `server.ini` when setting, creating, or starting. Users can also write an IP to that file. All other components get server IP and URL from the cached value. This way, credentials only needed to create/start/stop/delete a server. If IP becomes invalid, try using project ID / instance name / Ansible dynamic inventory to update it. If that also doesn't work, server is unreachable.
- Standardize bucket naming so that users don't have to provide it. For example, `<project-id>-loom`. Could even create bucket in project if it doesn't already exist.