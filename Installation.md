#Installation#

The easiest way to install the system is through the create_installers script, which will generate matching configuration files for each piece, and package them into .zip or .tar.bz2 files.

####The Installer####
The Installer(create_installers.py or a binary compiled from it) is a graphical TUI for creating the packages for a whole Connection Automation/Brokerage System.

The Installer must be in the top directory of a file system arranged like the git repository. That is it must be in a directory that contains the directory Source, which contains the directories Agent, Broker, Client, and Interface. Each of these directories has a 'build' directory with any compiled items or installation scripts, according to the directory.  
The Installer probably only runs on Linux.

Be careful, if you use the SSL key generation provided in the Installer, then those keys will remain in Source/Shared for future use. Make sure these remain secure. The Source/Shared directory is also the directory in which to place needed certificates before running the installer, in order to distribute these with the installer packages.

####The Client####
The Client(CABS_client.py or a binary compiled from it) needs to be installed into a location with its CABS_client.conf file, its Header.png, and any .pem files needed.

The Client has a script install_client.sh for Linux, and Install_CABS_Client.exe for Windows.

####The Agent####
The Agent(CABS_agent.py or a binary compiled from it) needs to be installed into a directory (any directory on Linux, `Program Files\CABS\Agent\` or `Program Files (x86)\CABS\Agent\` on Windows). Along with it there must be it's CABS_agent.conf file and any .pem files needed. Along with this it must be configured to run on system start. On Windows this is done through scheduling a task with win_agent_createtask.xml. On Linux this is done through an init script and the 'cabsagent' script.

The Agent has a script install_agent.sh for Linux, and Install_CABS_Agent.exe for Windows.

####The Broker####
The Broker requires that the MySQL database be configured beforehand (the script setupDatabase.py will look at the CABS_server.conf file and configure the database, but this still requires a user and password created on that database beforehand). The Broker must be in the same directory as the CABS_server.conf and any needed .pem files (specified in CABS_server.conf as the SSL_Priv_Key and SSL_Cert for the Broker's certificate, and the Auth_Cert for a certificate from the Authentication Server).

The Broker has a script installer.sh for Linux.

####The Interface####
The Interface is a Django app, so it can be installed like any Django app, as long as there is a database in the settings called cabs, and LDAP authentication is correctly set. There also needs to be a web server. As of now, there is no need for any static file serving with this app. The best way to install this manually is to look at the installer provided. It is important that the proper certificates be placed in the proper location; the certificates for the website, and the certificate to connect to the Authentication Server.

The Interface has a script interface_install.sh meant for Debian Systems, which must be placed by the create_installers script, with it's generated configuration file.