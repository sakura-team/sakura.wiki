## Authentication management
* **Get server authentication data**
```
GET /auth-data
```
returns:
```
auth-data: <server-auth-data>
```

## Daemons management

* **List Sakura daemons.**
```
GET /daemons
auth-data: <client_auth_data>
```
returns:
```
daemons: [ { daemon-id: <daemon-id>, daemon-desc: <daemon-desc> }, ... ]
```

* **Register a Sakura daemon running on a given host.**

MOVE TO RELEVANT API

```
POST /daemons
auth-data: <client_auth_data>
host: <hostname>
port: <tcp_port>
```
returns:
```
daemon-id: <daemon-id>
```
Note: this request will be denied to users who are not admin.

## Operator classes management
* **List operator classes.**
```
GET /opclasses
auth-data: <client_auth_data>
```
returns:
```
opclasses: [ <opclass>, ... ]
```
with `<opclass>` as follows:
```
{
    op-cls-id: <operator-class-id>,
    op-cls-name: <operator-class-name>,
    daemon-id: <daemon-id>,
    tags: [ <tag>, ... ]
}
```

## Workflow management
* **Instanciate an operator.**
```
POST /operators
auth-data: <client_auth_data>
op-cls-id: <operator-class-id>
```
returns:
```
op-id: <operator-id>
```

* **Delete an operator (and links involving it).**
```
DELETE /operators/<op-id>
auth-data: <client_auth_data>
```
Deletes the operator and its related links.

* **Get operator input info.**
```
GET /operators/<op-id>/inputs
auth-data: <client_auth_data>
```
returns:
```
inputs: [ <input>, ... ]
```
with `<input>` as follows:
```
{
    columns: [ <col-desc>, ... ]
}
```
with `<col-desc>` as follows:
```
{
    label: <col-label>,
    type: <col-type> or null
}
```
Note: a null value means that information cannot be determined yet.
This may be the case for example if the inputs of the operator are not connected yet.
In any case, a label must be provided to help the user understand which connection is expected.

* **Get operator output info.**
```
GET /operators/<op-id>/outputs
auth-data: <client_auth_data>
```
returns:
```
outputs: [ <output>, ... ]
```
with `<output>` as follows:
```
{
    columns: [ <col-desc>, ... ],
    num-rows: <num-rows> or null
}
```
with `<col-desc>` as follows:
```
{
    label: <col-label>,
    type: <col-type>
}
```
Note: 
* 0 outputs means that the operator definitely has no output (e.g. visualization) 
* 0 columns in a given output means that output description cannot be known yet. This may be the case for example if the inputs of the operator are not connected yet.

* **Link 2 operators.**
```
POST /links
auth-data: <client_auth_data>
src-op-id: <source-operator-id>
src-out-id: <source-operator-output-id>
dst-op-id: <destination-operator-id>
dst-in-id: <destination-operator-input-id>
```
returns:
```
link-id: <link-id>
```

* **Delete a link between 2 operators.**
```
DELETE /links/<link-id>
auth-data: <client_auth_data>
```
Deletes the link.

* **Create an iterator over the results of an operator.**
```
POST /iterators
auth-data: <client_auth_data>
op-id: <operator-id>
out-id: <operator-output-id>
step: <how-much-rows-to-advance-at-each-step>
```
returns:
```
iter-id: <iterator-id>
```

* **Delete an iterator.**
```
DELETE /iterators/<iterator-id>
auth-data: <client_auth_data>
```
Deletes the iterator.

* **Iterate over values.**
```
GET /iterators/<iterator-id>/<row-index>
auth-data: <client_auth_data>
```
returns:
```
data: [ <record>, ... ]
next-row-index: <row-index-plus-step> or null if at the end
```
with `<record>` as follows:
```
[ <value>, ... ]
```
Notes:
* if data is invalidated (input chain was altered), automatically recreate an iterator with the same id.
* the number of `<record>`s should match the `<step>` specified when the iterator was created.
(unless we are at the end of the results).
* the number of `<value>`s should match the number of columns the operator output has.
