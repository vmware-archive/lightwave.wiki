## Deploy lightwave on Google cloud (GCE)

### With Photon OS

1. Uploade PhotonOS base image built for GCE 

Log in to your GCE account and create a project, i.e. named 'lightwave domain'. Go to https://vmware.github.io/photon/ to download PhotonOS image built for GCE and upload to your GCE project.

2. Launch a PhotonOS instance

Browse to 'Compute Engine' -> 'VM instances' -> 'CREATE INSTANCE', from where we will set up lightwave domain with first domain controller. You should be able to choose '1G' memory, and make sure you choose 'customer image' and browse to your project and choose the PhotonOS image you uploaded in step 1. Click to enable 'http/https'.


3. Set hostname

This will be your first Lightwave Instance.  Click on the VM instance launched in step 2 and click 'edit' and browse to "Custom metadata" and add two properties:

(1) "hostname" = FQDN of your host, for instance, "lw-dc01.photon.local' 
(2) "startup-script" = 
"#!/bin/bashhostname
$(curl --silent "http://metadata.google.internal/computeMetadata/v1/instance/attributes/hostname" -H "Metadata-Flavor: Google")

Step (2) allows you to preserve your host name during instance reboot.


Additionally, please download gcloud 


### With Ubuntu