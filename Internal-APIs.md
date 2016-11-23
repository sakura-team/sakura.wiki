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

* Login to the system
```
POST /sessions
user: <username>
auth-data: <client-auth-data>
```
returns:
```
session: <session_id>
```

### Admin actions (the user must be admin)
* Register a Sakura daemon running on a given host.
```
POST /daemons
session: <session_id>
host: <hostname>
port: <tcp_port>
```


