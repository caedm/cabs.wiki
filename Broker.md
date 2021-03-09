## Purpose of the Broker

The main purpose of the broker is to interface with CABS clients to connect end users with available machines, or reconnect users to existing connections.  

After client authentication, the broker returns a list of pools to a client.  The user selects a pool from the list, and the broker then looks to see if there is an existing session for that user in that pool.  If there is an existing session, the user is prompted if they want to reconnect to that session.  If the user chooses to not reconnect to that session, the broker flags the unwanted machine as "autoit2" and it will be rebooted.

If there is not an existing session in the chosen pool, the broker chooses a random machine in that pool and creates a provisional reservation for that user on that machine.  That reservation is solidified when the user logs in and the agent reports the user is logged in.

If a user receives a provisional reservation, but does not actually log in; disconnects, and asks for another machine in that pool, the user will not be sent back to the original provisional reservation, but will instead be issued a new provisional reservation.

The broker receives heartbeat updates from the agents and stores the status of all of the remote workstations in the database. 

The broker is both multi-threaded and can be clustered.  Multiple cabs brokers can use the same database to allow for more simultaneous connections.

## Twisted

## Broker API


