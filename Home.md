## What is CABS?
CABS, or Connection Automation Broker System, was designed and written by the Brigham Young University College of Engineering and Technology to allow students to connect remotely to do their homework on university owned machines.  The CABS client allows a user to supply a username and password, and receive a list of pools of computers they can connect to, based on their LDAP group memberships.  Once a user chooses a pool to connect to, they are assigned a machine in that pool, and their computer establishes a connection to that remote machine.

This system was initially coded to handle brokering connections to HP's RGS protocol, but is also currently being used to broker Microsoft RDP connections as well.  It could also be adapted to be used for ssh, or any other client protocol.

## Architecture overview

### Broker
The broker is in charge of assigning machines to remote clients. If using LDAP, it first receives the user's login information from the CABS client and uses it to authenticate with LDAP. Then it gets a list of available agents from the database and chooses one to pass to the CABS client. Additionally, the broker periodically receives a heartbeat from each agent which it uses to update the agents' states in the database.

### Client
The client sends the user's LDAP login information and any additional arguments (such as pool name). In return, the broker sends the address of an available agent. The CABS client then runs the remote desktop application and passes the agent's address as an argument. The connection it establishes is independent to the broker.

### Agent
The agent monitors the remote desktop host and reports its state. It sends a heartbeat every minute to the broker to say that it is either available or in use. The agent also listens for instructions from the broker such as to perform a system reboot. If the agent is not yet registered in the database, the broker will receive its heartbeat and add it to the database, but will not assign it to any pools.

### Auto-It Checker
Used only for RGS configurations, this tool automates system management tasks. It communicates with the broker and watches for agents that have stopped sending heartbeats. When it sees that an agent is down, it attempts to fix it by telling the broker to reboot the agent's machine. After a while, if the agent still doesn't come back online, the auto-it watcher tells the embedded server management to power cycle the unresponsive agent. This usually resolves hung systems.

### Database
The database holds many relevant tables, most notably lists the lists of available agents and pools. Agents are automatically added to the database as they start sending heartbeats to the broker. Pools and agents can be managed using the Admin site.

### Admin Site
The admin site can be set up for LDAP authentication. It configures the database to manage which agents are available and who can connect to them. The admin site can create pools, add agents to them, and restrict pools to certain groups.

### LDAP
For organizations with user authentication, CABS can be set up with LDAP compatibility. With LDAP enabled, users need to authenticate in order talk to the broker. They can connect to agents within certain pools based on their group membership. Admins also have to authenticate in order to access the admin site.

## System compatibility
All the components were written in Python and could theoretically be supported on any operating system with a bit of work.  The client currently has been tested on Windows, Linux and Mac.  The agent has been tested on Windows and Linux.  The broker and management website have been tested on Linux.  The Auto-It checker has only been written for and tested on Windows.

|   | Windows | Linux | macOS |
|--|:-:|:--:|:-----:|
|**Broker**| No |✓ Yes | No |
|**RDP GUI Client**|✓ Yes | No| No|
|**RDP CLI Client** | No |✓ Yes |✓ Yes |
|**RGS GUI Client**|✓ Yes |✓ Yes | No|
|**RGS CLI Client**| No | No |✓ Yes |
|**Agent**|✓ Yes |✓ Yes | No|
|**RDP GUI Client**|✓ Yes |No | No |
|**Database**|  No |✓ Yes |  No |
|**Admin Site**|  No  |✓ Yes | No|
|**Auto-It Checker**|✓ Yes |No | No |

Note that a "No" in most cases does not mean it is incompatible, but rather that it has not yet been tested on that operating system.


## Frequently asked questions
###  What connection protocols are supported
RDP and RGS are completely supported and already implemented, but adding new protocols is not that hard.  
 
### Can a broker handle multiple protocols simultaneously?
Currently no.  When a client connects to a broker, it is assumed that all of the agents querying that broker are all using the same connection protocol, such as RGS, or ssh, or RDP.  There is currently no code on the broker to keep track of what connection protocols an agent can or client talk.  The current method to support more than one protocol is to run more than one broker server on separate machines or ports and use different branded clients connecting on different server ports or IP addresses to establish connections.

### Why Python?
Python was chosen for portability between Windows, Mac and Linux.


