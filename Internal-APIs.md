This page describes the internal APIs we will implement between Sakura components. 

## GUI -> WebServer

### Session management
* **Get server authentication data**
```
GET /auth-data
```
returns:
```
auth-data: <server-auth-data>
```

### Admin actions (the user must be admin)
* **Register a Sakura daemon running on a given host.**
```
POST /daemons
auth-data: <client_auth_data>
host: <hostname>
port: <tcp_port>
```

### Workflow requests
* **Instanciate an operator.**
```
POST /operators
auth-data: <client_auth_data>
op-class: <operator-class>
```
returns:
```
op-id: <operator-id>
```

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