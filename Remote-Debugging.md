# Remote debugging Cloudify code in PyCharm/IntelliJ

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

1. Add path mappings - these are pairs of folders that tell the debug which files and folders to match between the `host` and the `client`. An example would be `~/cloudify/cloudify-plugins-common/cloudify` —> `/opt/mgmtworker/env/lib/python2.7/site-packages/cloudify`.

## Running the debugger
### On the `host`

On the `host` machine just launch the newly configured debugger (like you normally would). You should see a message similar to this one:
```
Starting debug server at port 53100
Use the following code to connect to the debugger:
import pydevd
pydevd.settrace('0.0.0.0', port=53100, stdoutToServer=True, stderrToServer=True)
Waiting for process connection...
```

This means the `host` is ready, and it's waiting for incoming connections.

### On the `client`

This is a bit tricky. We will need to manually add a breakpoint inside the code.

1. Go to the relevant `python` file (e.g. `/opt/mgmtworker/env/lib/python2.7/site-packages/cloudify/utils.py`) and open it for editing (note that you may need to alter its permissions. Just run `sudo chmod a+w <file_name>`).

1. Find the relevant place in the code where you'll want to add the breakpoint, and add the two following lines:

    ```
import pydevd
pydevd.settrace('<host_ip>', port=<debug_port>, stdoutToServer=True, stderrToServer=True)
```

    Where `<debug_port>` is the port you've entered into the configuration in your IDE, and `<host_ip>` is the local IP of your `host` machine.

1. Restart the relevant cloudify service (e.g. `sudo systemctl restart cloudify-mgmtworker`).

1. Get the code to run, whether by running some workflow, or by any other means.

If all went well, when the code reaches your breakpoint, you will be in the debugger inside your IDE.