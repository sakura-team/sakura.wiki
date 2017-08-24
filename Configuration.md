## Hub configuration

Hub configuration must be written in file `/etc/sakura/hub.conf`, using json format.
Configuration options are:
* `web-port`: TCP port used to serve the web interface (e.g. `80`)
* `hub-port`: TCP port used to communicate with daemons (e.g. `10432`)


web-port": 8081,
    "hub-port": 10432,
    "work-dir": "$HOME/.sakura"


## Daemon configuration
Daemon