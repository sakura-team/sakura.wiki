
Sakura deals with several kinds of objects, such as datastores, databases, dataflows.

Each of these objects has an access-scope tag, defining how its access is restricted:
* **open** means any logged in user can access (read) this object and modify (write) it.
* **public** means any logged in user can access (read) this object. Only users with a specific **write** grant can modify (write) it.
* **restricted** means any logged in user can see that this object exists (it is listed). Only users with a specific **read** or **write** grant can access (read) or modify (write) it.
* **private** means the object is hidden to all users except those with a specific grant.

These rules can be translated to the following table:

|               | open    | public | restricted | private |
|---------------|---------|--------|------------|---------|
| **owner**     | own     | own    | own        | own     |
| **user_rw**   | (write) | write  | write      | write   |
| **user_ro**   | (write) | (read) | read       | read    |
| **other**     | write   | read   | list       | hide    |
| **anonymous** | list    | list   | list       | hide    |