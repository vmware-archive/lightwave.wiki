### Lightwave Directory

* ACL support

### Lightwave Certificate Authority

* AIA extension added to the issued certificates and CRLs, This improves the root certificate discovery
* CSR client side validation for hostname, CSR can be validated by trusted services act as RA in PKIX framework.
* New option to allow multiple SAN in SSL certificate, This allows certificate generation for servers behind LB and certificates for K8S masters. 
* Logging improvements when the service runs in a container.
* [Preview, not enabled by default] REST endpoints for certificate authority.
* Build cleanup

### Lightwave Domain Name Server


### Lightwave token service

* Support K8S