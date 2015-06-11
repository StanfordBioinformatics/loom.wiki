# User roles and access permissions
Users have access to the same set of tasks through either the command line interface or the web portal. Various roles exist, each coming with its own set of permissions:

##### Viewer
- Can see data objects to which he/she is given access.

##### Analyst
- Can execute applications or pipelines to which he/she is given access.
- Can execute on any inputs that he/she is able to view.
- Can import new inputs from an external source.

##### Developer
- Can create new applications.
- Can create new pipelines (concatenations of applications or pipelines).

##### Manager
- Can assign roles for any users assigned to him/her and grant access to any data, applications, or pipelines assigned to him/her. Cannot assign users to administrator role.
- Can create new accounts with access to any data, applications, or pipelines assigned to him/her.

##### Administrator
- Can access deep system components: the database, the file storage, queues, and OS level access to master, workers, web server, and web portal.
- Can delete objects from the database or file storage.
- Can assign other users to the role of administrator.
- Can initialize a database or file storage system.
- Can change the configuration of database or file storage.
- Has all permissions from other roles.

Action | Role | via CLI | via web portal
:-------------------------------|:--------------|:---|:---
Browse and retrieve results     | Viewer        | Y | Y
Import new data                 | Analyst       | Y | Y
Execute application or pipeline | Analyst       | Y | Y
Create a new application        | Developer     | Y | ?
Create a new pipeline           | Developer     | Y | Y
Assign or revoke access to data, applications, or pipelines | Manager | Y | Y
Assign or revoke roles          | Manager       | Y | Y
Create or inactivate accounts   | Manager       | Y | Y
Kill an analysis run            | Analyst       | Y | Y
Restart a halted analysis run   | Analyst       | Y | Y
Restart an analysis run with modifications | Analyst | Y | Y
Initialize/configure database   | Administrator | Y | N
Initialize/configure web server | Administrator | Y | N
Initialize/configure web portal | Administrator | Y | N
Initialize/configure storage    | Administrator | Y | Y
Configure master                | Administrator | Y | Y
Configure workers               | Administrator | Y | Y
View global access logs         | Administrator | Y | Y