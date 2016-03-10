#CABS
Connection Automation/Brokerage System.

CABS is a system designed to be used to authenticate and keep track of clients
making remote connections to pools of remote machines. It was built especially
to work with HP's RGS system, as a replacement for their now discontinued SAM
(Session Allocation Manager) software, however CABS is a versatile system that
can be adapted to many connection types.

## Overview of a Typical Connection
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

##The Individual Pieces
A complete CABS setup includes several working parts: the broker, the client,
the agent and the interface.

###The Broker
The Broker is the heart of CABS. It acts as a custom server, receiving
information from the Agents about it's machines, handling requests from the
clients, and authenticating them against an LDAP or Active Directory server. It
manages all of this through a MySQL server that can be local, or remote, and
can be shared among multiple Brokers for load balancing.

###The Client
The Client can open the RGS receiver to a connection after receiving the
connection data from the Broker. Alternatively, the Client can be told to
execute a different command upon receiving the connection information.

###The Agent
The Agent is a daemon process that runs upon machine startup, and will report
to the Broker the logged in users every set amount of time. This way the Broker
knows if a machine in its pools is active and/or in use.

###The Admin Interface
The Interface is a Django website that works directly with the Broker. It is
not required, but it makes it much simpler to add and remove machines,
configure pools, change settings, and monitor Broker history. It must be
connected to the same database that the Broker uses. It authenticates using an
LDAP or Active Directory group.

####Graphing
CABS Graph is an appendage to the interface. It generates usage graphs of all
the machines every five minutes and copies them over to the interface.
