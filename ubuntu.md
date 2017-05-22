# Building Lightwave on Ubuntu (17.04)

## Prerequisite packages to build lightwave
You need to have following dependancies installed on the Ubuntu system to  build lightwave 

### Install build tools and libraries 
    apt-get install libcurl4-openssl-dev libjansson-dev debhelper autoconf libtool automake autotools-dev dh-autoreconf

### Install Krb5, openssl, ldap sqlite3 etc 
    apt-get install heimdal-multidev krb5-multidev libdb-dev libkrb5-dev libldap2-dev libsqlite3-dev libssl-dev libboost-all-dev haveged libsasl2-dev uuid-dev

### Install Java JDK and support libraries
    apt-get install devscripts ant maven tomcat8 default-jdk openjdk-8-jre ant-contrib 

