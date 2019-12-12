1. Download the scripts in WAS Deployment Manager host or in Standalone WAS host

Run `git clone https://github.com/dvarounis/was-installer.git` into your WAS user $HOME

2. In case you are using Linux Environment edit the WAS parameters in wrapper script installer.sh like the following:

     #Path to WAS DMGR profile
     DMGR_HOME="/opt/ibm/websphere/appserver/profiles/Dmgr01"
     #Prefer RMI Connector for most deployments, especially most time consuming
     CONNECTOR_TYPE="RMI"
     #BOOTSTRAP_ADDRESS Port(used for RMI Connector)
     CONNECTOR_PORT=9809
     #Prefer large XmX in case of large EAR applications
     WSADMIN_HEAPSZ="-Xms256m -Xmx4096m"

3. Edit topology.sample.xml to match your WAS application topology