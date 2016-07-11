# Remote debugging in PyCharm/IntelliJ

This tutorial will help you debug code running on a remote machine (or a VM, etc.) in the convenience of your own IDE.

### Prerequisites:
* A host machine (the `host`) running PyCharm/IntelliJ
* A remote machine/VM (the `client`) with python installed

## Preparations
### Installing `pydevd` on the `client`
In order to connect to the local debugger, the `client` needs to be able to send its data. This is done using the `pydevd` package.

1. On the `client`, source the relevant `virtualenv` (e.g. `/opt/mgmtworker/env/bin/activate`).

1. Run `pip install pydevd`.

> Note that the install might fail due to permission issues. In that case, one (hacky) solution is to `chown` the relevant folder (e.g. `/opt/mgmtworker`), then run `pip install`, and revert to the original permissions. You *will* need `sudo` permissions for that.

1. Run `sudo chown -R <user>:<user> <relevant_folder>`.

1. Source the virtual environment.

1. Run `pip install pydevd`.

1. Run `sudo chown -R root:root <relevant_folder>`.

### Adding a listener on the `host`

1. In PyCharm/IntelliJ go to `Run/Debug Configurations` (go to `Run` --> `Edit Configurations`).

1. Click on the `+` sign to add a new configuration.

1. Choose `Python Remote Debug`.

1. In the `Local host name` field enter `0.0.0.0`.

1. In the `Port` field enter some port number that's higher than 1024. 

1. Add path mappings - these are pairs of folders that tell the debug which files and folders to match between the two computers. An example would be `~/cloudify/cloudify-plugins-common/cloudify` —> `/opt/mgmtworker/env/lib/python2.7/site-packages/cloudify`.