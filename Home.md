## What is CABS?
CABS, or Connection Automation Broker System, was designed and written by the Brigham Young University College of Engineering and Technology to allow students to connect remotely to do their homework on university owned machines.  The CABS client allows a user to supply a username and password, and receive a list of pools of computers they can connect to, based on their LDAP group memberships.  Once a user chooses a pool to connect to, they are assigned a machine in that pool, and their computer establishes a connection to that remote machine.

This system was initially coded to handle brokering connections to HP's RGS protocol, but is also currently being used to broker Microsoft RDP connections as well.  It could also be adapted to be used for ssh, or any other client protocol.

## Architecture overview

## System compatibility
All of the components have been written in Python and could theoretically be supported on most any operating system with a bit of work.  The client currently has been tested on Windows, Linux and Mac.  The agent has been tested on Windows and Linux.  The broker and management website have been tested on Linux.  The Auto-It checker has only been written for and tested on Windows.

## Frequently asked questions
###  What connection protocols are supported?

### Can a broker handle multiple protocols simultaneously?

### Why Python?




