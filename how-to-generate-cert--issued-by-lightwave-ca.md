# How To Generate a Certificate Issued by the Lightwave Certificate Authority (CA)?

## Steps

1. Generate a Public/Private Key pair

    /opt/vmware/bin/certool --genkey  
                            --privkey=\<path to private key\>  
                            --pubkey=\<path to public key\>  

2. Get the Lightwave CA issue a certificate for this Key Pair

    /opt/vmware/bin/certool --gencert  
                            --privkey \<path to private key\>  
                            --cert \<path to generated cert file\>  
                            --server \<IP Address or FQDN of Lightwave CA\>  
                            --srp-upn \<UPN of user in Lightwave Directory\>  
                            --srp-pwd \<password corresponding to UPN\>  

