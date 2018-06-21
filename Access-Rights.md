
Sakura deals with several kinds of objects, such as datastores, databases, dataflows.

Each of these objects has an access-scope tag, defining how its access is restricted:
* **open** means any logged in user can access (read) this object and modify (write) it.
* **public** means any logged in user can access (read) this object. Only users with a specific write grant (user_rw) can modify (write) it.
* **restricted** means any logged in user can see that this object exists (it is listed). Only users with a specific read (user_ro) or write (user_rw) grant can access (read) or modify (write) it.
* **private** means the object is hidden to all users except those with a specific grant.

These rules can be translated to the following table:

|               | open    | public | restricted | private |
|---------------|---------|--------|------------|---------|
| **owner**     | own     | own    | own        | own     |
| **user_rw**   | (write) | write  | write      | write   |
| **user_ro**   | (write) | (read) | read       | read    |
| **other**     | write   | read   | list       | hide    |
| **anonymous** | list    | list   | list       | hide    |

Notes:
* **own** > **write** > **read** > **list** > **hide**: e.g. if you can write, you can also read and list the object.
* a **list** grant allows access to object metadata too.
* a **list** grant allows a logged in user to request the owner for a higher grant.
* only the **owner** is allowed to give or remove specific grants.
* cases marked with parenthesis should not be seen (some users got grants that the access-scope already allowed!)
* when "anonymous", one is not allowed to create a new dataflow. (this case is specific to dataflows, because creating a database requires "write" access to the datastore, which is not possible when "anonymous" anyway.)
 