## `nc_tensorboard`

This [Tensorboard](https://www.tensorflow.org/tensorboard) OnDemand app runs through an authenticating reverse proxy. 

Tensorboard doesn't provide any kind of authentication for its web interface, so on a shared environment, anybody 
knowing the hostname and port number of a running Tensorboard instance can connect to it.

To mitigate this, Stanford Sherlock implemented an authentication mechanism in this app that basically sets a browser cookie in the OnDemand 
interactive app page (through the "Connect to Tensorboard" button), which is then checked by the authenticating 
reverse proxy to control access to the Tensorboard web interface. 

Without that cookie, access to the Tensorboard 
web interface is refused. And if the cookie is ever lost, users can re-create it by visiting the 
"My Interactive Sessions" page and clicking the "Connect" button again.

## Setup

To use this OOD app, you need to install the following on every node, e.g. to a shared directory such as NFS or Lustre, or if you don't have either just rsync the generated directories consistently between all nodes.

* Tensorboard Installation - Choose one of the following. Using an environment allows dependencies to avoid getting modified by the system, obtain older or newer packages than the system has, and allow multiple versions of tensorboard to be maintained.
    * Python virtualenv
    * Anaconda Environment `tensorboard`
* Lmod module `tensorboard` - This lmod module will then be used to set the command `tensorboard` in the PATH. You can create different .lua files can be labeled with different Python + tensorboard versions so some users can downgrade as needed.

### Python virtualenv

### Anaconda Environment

### `module load tensorboard`

There needs to be a python virtualenv, or anaconda environment with tensorboard installed, that we can load through an Lmod module.
