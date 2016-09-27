Loom needs a way for users to specify roles and scopes for instances and service accounts. Re-using a premade service account is undesirable because it results in the creation of too many API keys. To solve these issues, I propose the following:

### Proposed design

- Creating a Loom server using the Loom client also creates a new service account.
- The server and worker instances run as the created service account.
- This service account should not be used by any other servers.

    - This means that only one API key per service account is needed.
    - In addition, when the server instance is deleted, we know that it is safe to delete its service account.

- Deleting a Loom server also deletes its service account.
- Users can specify roles and scopes using settings.

### Implementation details

- After creating the service account, the Loom client creates and saves an API key, creates the server instance, and copies the API key to the server. This allows the server to run as the service account.
- When the server creates a worker instance, it copies the API key to the worker instance. This allows the worker to run as the service account.
- To ensure uniqueness, service accounts are named after the server. For instance, if the server is called "loom", the service account unique ID is also "loom".
- The user creating or deleting a Loom server needs to have permissions to create service accounts and grant roles. Other users can upload and run files and workflows without these permissions.
- Users can specify scopes and roles using the following settings (shown with their defaults):
```
    SERVICEACCOUNT_SCOPES: ["cloud-platform"]
    SERVICEACCOUNT_ROLES: ["roles/editor"]
```

### Custom service accounts

The above is default behavior. Users can also specify a custom service account using the following settings ("None" is the default value):
```
    CUSTOM_SERVICEACCOUNT_EMAIL: None  # service account email address
    CUSTOM_SERVICEACCOUNT_KEY: None    # path to JSON key
```
- In this mode, Loom does not create or delete service accounts or keys.
- It is the user's responsibility to ensure that the specified service account exists and has the appropriate scopes and roles.
- To prevent errors resulting from too many API keys being created, the user must provide a service account credential.