# How To Generate a Certificate Issued by the Lightwave Certificate Authority (CA)?

## Steps

1. Generate a Public/Private Key pair

	  Command:

        /opt/vmware/bin/certool --genkey  
								--privkey \<path to private key\>  
								--pubkey  \<path to public key\>

    Example:

		/opt/vmware/bin/certool --genkey  
								--privkey /home/joe/rui.key  
								--pubkey  /home/joe/rui.pub

2. Get the Lightwave CA issue a certificate for this Key Pair

    Command:

		/opt/vmware/bin/certool --gencert  
								--privkey \<path to private key\>  
								--cert    \<path to generated cert file\>  
								--server  \<IP Address/FQDN of Lightwave CA\>  
								--srp-upn \<User Principal Name in Lightwave Directory\>
								--srp-pwd \<password\>

    Example:

			/opt/vmware/bin/certool --gencert
									--privkey /home/joe/rui.key
									--cert    /home/joe/rui.crt  
									--server  dc-1.photon.local  
									--srp-upn administrator@photon.local  
									--srp-pwd 'Secret1!'
