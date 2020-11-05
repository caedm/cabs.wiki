#Changing Settings#
Through the Interface, most of The Broker's settings can be changed, but the Broker must be restarted independently.

Beyond that settings are changed by altering the respective .conf file and restarting the script, or by reinstalling the script with newly generated settings.

When changing any .conf file, be sure to change corresponding settings in other pieces.  
For example, if the CABS_client.conf file says the Client_Port is on port 18181, but the CABS_server.conf says to listen on port 18000, the system will not work.