#Security Information
- DOS attack protection:
- The Broker will blacklist any addresses that tries to connect too many times per minute, and notify the administrator.
- The Broker will blacklist any addresses that give incorrect credentials too many times per hour, and notify the administrator.

##Information Security
- All communication between the Client and Broker, the Broker and Database, or the Agent and Broker will be secured with the TLS protocol. The Broker's private key should be kept secure. The corresponding certificate should be distributed discretely with the Clients and Agents.

##Injection/Fuzzing
- The only user defined input that will be processed in a database call is their username requested pool, which will be sanitized with proper python SQL queries.
- The Broker never executes any commands containing user input.
- The Broker does not unpack any pickle modules received, and will not compile any code modules.
- The Client only accepts data from the Broker's address, and only on a connection The Client initiated.
- The Client checks any data from the Broker, to make sure the data is in the correct format.
- The Agent only reports, and does not accept incoming traffic.

##Buffer Overflow
- Both CABS and the library "twisted" are written in Python, a high-level language, rendering them immune to Buffer Overflow, the most common class of security flaw in network software. That's the assumption people make, anyways. In reality, Twisted (like everything else) uses lower-level libraries so it's still vulnerable to these.
