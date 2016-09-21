Loom needs a way for users to specify roles and scopes for instances and service accounts. Re-using a premade service account is undesirable because it results in the creation of too many API keys.

To solve these issues, I propose the following design:
- Creating a Loom server using the Loom client also creates two service accounts: one for the server, and one for its workers.
- The server instance runs as the server service account, and worker instances run as the worker service account.
- These service accounts should not be used by any other servers.

    - This means that only one API key per service account is needed.
    - In addition, when the server instance is deleted, we know that it is safe to delete these service accounts.

- Deleting a Loom server also deletes the two service accounts that were created for it.
- Users can specify roles and scopes using settings.

Implementation details:
- After creating both service accounts, the Loom client creates and saves API keys for both, creates the server instance, and copies both API keys to the server. This allows the server to run as the server service account.
- When the server creates a worker instance, it copies the worker service account API key to the worker instance. This allows the worker to run as the worker service account.
- To ensure uniqueness, service accounts are named after the server. For instance, if the server is called "loom", the server service account is called "loom", and the worker service account is called "loom-worker".
- The user running the client needs to have permissions to create service accounts and grant roles.
- Users can specify scopes and roles using the following settings (shown with their defaults):
```
    SERVER_SCOPES: ["cloud-platform"]
    SERVER_ROLES: ["roles/editor"]
    WORKER_SCOPES: ["cloud-platform"]
    WORKER_ROLES: ["roles/editor"]
```