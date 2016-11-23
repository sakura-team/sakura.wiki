This page describes the internal APIs we will implement between Sakura components. 

## GUI -> WebServer

### Authentication management
* **Get server authentication data**
```
GET /auth-data
```
returns:
```
auth-data: <server-auth-data>
```

### Daemons management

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
Note: this request will be denied to not-admin users.

### Operator classes management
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
    op-name: <operator-name>,
    daemon-id: <daemon-id>,
}
```

### Workflow management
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
    columns: [ <col-desc>, ... ] or null,
    num-rows: <num-rows> or null
}
```
with `<col-desc>` as follows:
```
{
    label: <col-label> or null,
    type: <col-type> or null
}
```
Note: a null value means that information cannot be determined yet.
This may be the case for example if the inputs of the operator are not connected yet.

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

* **Create an iterator over the results of an operator.**
```
POST /iterators
auth-data: <client_auth_data>
op-id: <operator-id>
out-id: <operator-output-id>
chunk-size: <max-num-rows-at-each-step>
```
returns:
```
iter-id: <iterator-id>
```