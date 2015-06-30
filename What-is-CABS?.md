# CABS
CABS stands for Connection Automation/Brokerage System.
It is a system designed to be used to authenticate and keep track of clients making remote connections to pools of remote machines. It was built especially to work with HP's RGS system, as a replacement for their now underdeveloped SAM (Session Allocation Manager) software, however CABS is a versatile system that easily can be adapted to many connection types.

##Features
* An easy to use Administrator web interface
* A tool for creating preconfigured installation packages
* All pieces are written in simple python, and are easily customization
* Ready-built Client and Agent binaries that do not require python
* Easily customizable configuration files
* An event-driven Broker/server built with [Twisted}(https://twistedmatrix.com/)

##Technical Details
### Overview of a typical connection
1. The Client sends a secure request to the Broker with user credentials, and the machines RGS version.
2. The Broker confirms the RGS version number, the user's credentials, and lists the available machine pools.
3. The user chooses from a machine pool.
4. The Broker finds an open machine in the pool's database, and puts an entry in the database assigning that user to the machine.
5. The Broker sends the client the connection information.
6. The Client opens an RGS connection to the blade with the given information.
7. The Agent on the blade confirms a connection to the Broker.
8. The Broker marks the connection as confirmed in the database, and makes a note in the log file.
9. On confirmed logoff the Agent tells the Broker the machine is free again.
10. The Broker makes a note in the log, then removes the entry from the database.


The Broker will be written in python, relying on the Twisted python package, which is an event-driven networking engine.
Another option would be the Tornado library, but in this case tornado would not provide any real advantage.
The typical speed bottleneck for this system will be the database server.

###Information on twisted:
Twisted is a event-driven networking engine, to allow asynchronous socket connection handling.
Twisted is licensed under the open source MIT license.
Twisted has a very clear API, and provides simplicity while adding security and speed.
All open tickets for twisted are not applicable bugs to this project, which will just be using a handful of the core functions.
Twisted has a nice add on to work directly with LDAP, for our authentication needs.
