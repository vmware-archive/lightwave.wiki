This will join a machine with Lightwave client binaries installed to a promoted Lightwave server.
Verify your networking configuration! The client MUST have a valid hostname set up and be able to reach the server. 

* Does "hostname -f" return a valid fully qualified hostname (e.g. client01.domain.com)? 
* Can you ping the server machine you are trying to join using its hostname? 

If so you are ready to join. See "Configure networking" below on how to set up the client's DNS.

    /opt/vmware/bin/domainjoin join yourdomain.com --password <password>  [--username Administrator@yourdomain.com]