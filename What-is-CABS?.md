#CABS
Connection Automation/Brokerage System.

CABS is a system designed to be used to authenticate and keep track of clients
making remote connections to pools of remote machines. It was built especially
to work with HP's RGS system, as a replacement for their now discontinued SAM
(Session Allocation Manager) software, however CABS is a versatile system that
can be adapted to many connection types.

## Overview of a Typical Connection
1. The Client sends a secure request to the Broker with user credentials, and the machine's RGS version.
2. The Broker confirms the RGS version number, the user's credentials, and lists the available machine pools.
3. The user chooses from a machine pool.
4. The Broker finds an open machine in the pool's database, and puts an entry in the database assigning that user to the machine.
5. The Broker sends the client the connection information.
6. The Client opens an RGS connection to the blade with the given information.
7. The Agent on the blade confirms a connection to the Broker.
8. The Broker marks the connection as confirmed in the database, and makes a note in the log file.
9. On confirmed logoff the Agent tells the Broker the machine is free again.
10. The Broker makes a note in the log, then removes the entry from the database.

##The Individual Pieces
A complete CABS setup includes several working parts: the broker, the client,
the agent and the interface.

###The Broker
The Broker is the heart of CABS. It acts as a central server, receiving
information from the Agents about it's machines, handling requests from the
clients, and authenticating them against an LDAP or Active Directory server. It
manages all of this through a MySQL database that can be local, or remote, and
can be shared among multiple Brokers for load balancing.  

###The Client
The Client software is what is installed on all of the end-user access devices.
Clients asks the broker for a free machine within the interested pool to connect to, and launches the RGS receiver to connect to the given agent machine.  Alternatively, the Client can be told to execute a different command upon receiving the connection information.

###The Agent
The Agent is a daemon process that runs on the RGS Sender machines at startup. It reports
to the Broker the logged in users every set amount of time. This way the Broker
knows if a machine in its pools is active and/or in use.  Agents also accept a limited number of secure commands from the Broker such as to restart the RGS Sender process or to reboot the Agent operating system.

###The Admin Interface
The Interface is a Django website that works directly with the Broker. It is
not required, but it makes it much simpler to add and remove machines,
configure pools, change settings, and monitor Broker history. It also includes usage graphs.  
It must be connected to the same database that the Broker uses. It authenticates using an
LDAP or Active Directory group.

###The Monitor
The Monitor script uses Auto-It to verify that each RGS Sender service is still functioning properly on each agent machine.  The monitor detects RGS Senders that are in a hung state and disables those machines from the active pools available on the broker.  The monitor will also take proactive steps to bring hung senders back on line if there are no currently logged-in users on a machine.  First, the monitor will disable a hung blade on the broker so no clients will attempt to use it.  The monitor then sends a command to the agent to restart the RGS Sender service on the machine in question.  If that does not resolve the problem it will instruct the agent to reboot the operating system.  Once the monitor sees that the RGS Sender service is back on line, it will once again allow connections to that Sender.  If an administrator manually disables an agent, then the monitor will ignore it completely.  

##System Requirements
 - We run the Broker and the Admin Interface on a Debian server. We have them on the same server for
 convenience, but they can be installed on separate machines. They should run fine on other
 distributions of Linux. Since the code is all in Python, they should run fine on Windows as well; however,
 we currently only have an install script for Linux.
 - We run the Agent on both Windows and Linux RGS blades.
 - We also run the Client on both Windows and Linux machines. We provide it to our students so
 they can install it on their own machines. When the RGS Receiver becomes available for OS X, we plan
 to create a version of the Client for it as well.
