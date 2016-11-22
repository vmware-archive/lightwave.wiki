Lightwave releases container images that allows simple/transparent deployment. Lightwave container encapsulate all the necessary configurations that require for server/client to function, i.e. promoting a lightwave server when deploying a lightwave server container; joining a lightwave client when deploying a lightwave client container etc. 

We also support lightwave container upgrade by separating business/data logic so that we can upgrade from one version to another without losing important service data.

## Lightwave Container [Installation]  (https://github.com/vmware/lightwave/blob/dev/STS-CONTAINER-DEPLOYMENT.md)

Example shell script for promoting a docker container (single node with host networking)
 See example code
    
    #!/bin/bash

    systemctl start docker
    systemctl enable docker

    # Define Domain Parameters
    LIGHTWAVE_DOMAIN='yourdomain.com'
    LIGHTWAVE_PASSWORD='P@ssw0rd'
    LIGHTWAVE_SITE='Default-first-site'
 
    LIGHTWAVE_CONFIG_DIR='/var/lib/vmware/config'
    LIGHTWAVE_CONFIG_PATH="${LIGHTWAVE_CONFIG_DIR}/lightwave-server.cfg"
 
    # Optional: If using a custom container tar, load it into docker
    # docker load < /tmp/vmware-lightwave-sts.tar
    mkdir -p $LIGHTWAVE_CONFIG_DIR
 
    # Create config file
    cat <<END > $LIGHTWAVE_CONFIG_PATH
    deployment=standalone
    domain=$LIGHTWAVE_DOMAIN
    admin=Administrator
    password=$LIGHTWAVE_PASSWORD
    site-name=$LIGHTWAVE_SITE
    first-instance=true
    hostname=\$(hostname -f)
    END
 
    # Start Container instance 
    docker run -d --name lightwave --privileged --net=host \
                -v /sys/fs/cgroup:/sys/fs/cgroup:ro \
                -v $LIGHTWAVE_CONFIG_DIR:/var/lib/vmware/config \
                vmware/lightwave-sts

Example shell script for promoting a docker container (single node with bridged networking)

    
## Lightwave Container [Upgrade]  (https://github.com/vmware/lightwave/blob/dev/STS-     CONTAINER-UPGRADE-BACKUP-RESTORE.md)