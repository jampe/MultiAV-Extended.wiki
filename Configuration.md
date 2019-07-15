# Structure
There are two main parts of the configuration file. The first part `MULTIAV` configures general options of the MultiAV:Extended tool. The second part addresses the plugins to use where each plugin has its own section like `PLUGIN-A`.
```
[MULTIAV]
VARIABLE=VALUE
...
[PLUGIN-A]
VARIABLE=VALUE
...
[PLUGIN-B]
VARIABLE=VALUE
...
```
# MULTIAV:Extended configuration
## General Settings
The first part of this section sets multiple configs which MultiAV:Extended requires regardless of the used scan strategy (configured later). The default options are the following:
```
[MULTIAV]
INITIAL_SCAN_TIME_AVERAGE=20
DOCKER_NETWORK_NO_INTERNET=10.192.212.0/24
DOCKER_NETWORK_NO_INTERNET_NAME=multiav-no-internet-bridge
DOCKER_NETWORK_INTERNET=10.168.137.0/24
DOCKER_NETWORK_INTERNET_NAME=multiav-internet-bridge
```
**INITIAL_SCAN_TIME_AVERAGE**: MultiAV:Extended tracks how long scans take on average. This is used to calculate multiple metrics depending on the scan strategy in use. This config defines the initial value in seconds.

**DOCKER_NETWORK_NO_INTERNET**: Defines the subnet to use for the docker network without internet access. Use the CDIR notation to define the networks base address and subnet mask.

**DOCKER_NETWORK_NO_INTERNET_NAME**: Defines the name of the docker network without internet access.

**DOCKER_NETWORK_INTERNET**: Defines the subnet to use for the docker network with internet access. Use the CDIR notation to define the networks base address and subnet mask.

**DOCKER_NETWORK_INTERNET_NAME**: Defines the name of the docker network with internet access.
## Scan Strategy Settings

### Local-No-Limit Strategy
```
SCAN_STRATEGY=local-no-limit
MAX_SCANS_PER_CONTAINER=1
```
### Local-Limit Strategy
```
SCAN_STRATEGY=local-limit
MAX_CONTAINERS = 8
MAX_SCANS_PER_CONTAINER=1
```
### Auto-Scale Strategy
```
SCAN_STRATEGY=auto-scale
EXPECTED_MACHINE_STARTUP_TIME=130
MINIMAL_MACHINE_RUN_TIME=480
MIN_MACHINES=1
MAX_MACHINES=16
MAX_SCANS_PER_CONTAINER=1
MAX_CONTAINERS_PER_MACHINE=8
CMD_DOCKER_MACHINE_CREATE=
```
# Plugin Configuration
```
PLUGIN_ID=10
#DOCKER_BUILD_URL_OVERRIDE=
DISABLED=1
```