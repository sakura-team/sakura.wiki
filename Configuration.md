## Hub configuration

Hub configuration must be written in file `/etc/sakura/hub.conf`, using json format.
Configuration options are:
* `web-port`: TCP port used to serve the web interface (e.g. `80`)
* `hub-port`: TCP port used to communicate with daemons (e.g. `10432`)
* `work-dir`: Directory used to manage hub internal data and central database (Optional, defaults to `/var/lib/sakura`)

## Daemon configuration

Daemon configuration must be written in file `/etc/sakura/daemon.conf`, using json format, on the machine where the daemon should run.
Configuration options are:
* `hub-host`: Hostname or IP address of the machine running the Hub software (e.g. `sakura.imag.fr` or `localhost`)
* `hub-port`: TCP port to connect to the Hub (e.g. `10432`)
* `daemon-desc`: Short string to identify this daemon on the web interface
* `operators-dir`: Parent directory where code of operators should be found
* `data-stores`: List of Database management systems that can be accessed from this Sakura daemon. This list may be empty. See below.

Each data store is configured with the following attributes:
* `host`: Hostname or IP address of the machine running the Database management system. If not found, a connection on the local machine will be set up. This kind of local setup is **recommended** for performance reasons (having the daemon run the operators on the machine where the data is stored is the most efficient).
* `admin-user`: Database user Sakura may use to manage uHub configurationser rights, explore the list of databases, etc.
* `admin-password`: Database user Sakura may use to manage user rights, explore the list of databases, etc.
* `driver`: sakura driver needed to communicate with this Database management system. See below.

For now, Sakura only provides one database driver:
* `postgresql`: PostgreSQL database management system, optionally with the postgis extension.

## Debugging information

Tests scripts `test/run-daemon.sh` and `test/run-hub.sh` automatically create an appropriate configuration file when started. (And `test/run-backend.sh` just calls those 2 scripts.)
