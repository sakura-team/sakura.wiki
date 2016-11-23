This page describes the internal APIs we will implement between Sakura components. 

## GUI -> WebServer

### Session management
* Get server authentication data
```
GET /auth-data
```
returns:
```
auth-data: <server-auth-data>
```

### Admin actions (the user must be admin)
* Register a Sakura daemon running on a given host.
```
POST /daemons
auth-data: <client_auth_data>
host: <hostname>
port: <tcp_port>
```

### Workflow requests
* Instanciate an operator.
```
POST /operators
auth-data: <client_auth_data>
op-class: <operator-class>
```
returns:
```
op-id: <operator-id>
```


