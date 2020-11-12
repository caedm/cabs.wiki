
The agent is a Python script, typically run as a service, that monitors what users are logged in, and if the protocol-specific process is still functioning and ready for client connections.  

## Checking to see if a user is logged in

The agent does not care how a user is logged in, whether from the local terminal, via ssh, RDP, etc, only that a user is logged in.  It reports this information back to the broker in heartbeats.

## Agent checks

The agent checks to make sure that a client can connect to that agent server with whatever protocol is specified in the agent config or code.  The agent then reports back to the broker if that machine is able to handle a connection.

### Default agent check

### Custom agent checks

## Heartbeats

The agent reports back to the broker often to tell the broker that it is still there, the agent is running, who is logged in, and the status of the protocol-specific check.  The heartbeat information can be viewed in the [[admin website]].

## Agent config