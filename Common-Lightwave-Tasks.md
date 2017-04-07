
-   1[VMDir](#CommonLightwaveTasks-VMDir){.toc-link}
    -   1.1[Verify Directory is
        Running](#CommonLightwaveTasks-VerifyDirectoryisRunning){.toc-link}
    -   1.2[Unlock User and Reset
        Password](#CommonLightwaveTasks-UnlockUserandResetPassword){.toc-link}
    -   1.3[Extend User Password
        Lifetime](#CommonLightwaveTasks-ExtendUserPasswordLifetime){.toc-link}
    -   1.4[Create new
        user](#CommonLightwaveTasks-Createnewuser){.toc-link}
    -   1.5[Check group
        membership](#CommonLightwaveTasks-Checkgroupmembership){.toc-link}
    -   1.6[Add user to
        group](#CommonLightwaveTasks-Addusertogroup){.toc-link}
-   2[STS](#CommonLightwaveTasks-STS){.toc-link}
    -   2.1[Verify STS endpoint
        (request token)](#CommonLightwaveTasks-VerifySTSendpoint%28requesttoken%29){.toc-link}
    -   2.2[Extend SSO Token
        Lifetime](#CommonLightwaveTasks-ExtendSSOTokenLifetime){.toc-link}
    -   2.3[Extend SSO Refresh Token
        Lifetime](#CommonLightwaveTasks-ExtendSSORefreshTokenLifetime){.toc-link}
-   3[Active Directory
    Integration](#CommonLightwaveTasks-ActiveDirectoryIntegration){.toc-link}
    -   3.1[Join
        AD](#CommonLightwaveTasks-JoinAD){.toc-link}
    -   3.2[Verify AD
        Functionality](#CommonLightwaveTasks-VerifyADFunctionality){.toc-link}
    -   3.3[Leave (unjoin) AD
        domain](#CommonLightwaveTasks-Leave%28unjoin%29ADdomain){.toc-link}
-   4[VMDNS](#CommonLightwaveTasks-VMDNS){.toc-link}
    -   4.1[List
        Zones](#CommonLightwaveTasks-ListZones){.toc-link}
    -   4.2[List
        Records](#CommonLightwaveTasks-ListRecords){.toc-link}
    -   4.3[Add
        Record](#CommonLightwaveTasks-AddRecord){.toc-link}
    -   4.4[Add
        Fordwarder](#CommonLightwaveTasks-AddFordwarder){.toc-link}
    -   4.5[List
        Fordwarders](#CommonLightwaveTasks-ListFordwarders){.toc-link}
    -   4.6[Remove
        Fordwarder](#CommonLightwaveTasks-RemoveFordwarder){.toc-link}



VMDir {#CommonLightwaveTasks-VMDir}
-----

### Verify Directory is Running {#CommonLightwaveTasks-VerifyDirectoryisRunning}

ldapsearch -x -b "" -s base -h &lt;localhost or server hostname&gt;
"objectclass=\*"

 

**verify SSL:**

 

LDAPTLS\_CACERT=/opt/vmware/share/config/vmdircert.pem ldapsearch -x -b
"" -s base -H ldaps://***dc01.example.com***:636 "objectclass=\*"

(must use correct ***FQDN for hostname***, including server name, to
match certificate subject name)

 

verify Kerberos

\
First, initialize your kerberos credentials:

/opt/likewise/bin/kinit Administrator@***example.com***

 

    /opt/likewise/bin/ldapsearch -d 1 -Y GSSAPI -b "" -s base -h 127.0.0.1 "objectclass=*"

 

Skip Hostname Canonicalization 

    /opt/likewise/bin/ldapsearch -d 1 -N -Y GSSAPI -b "" -s base -h 127.0.0.1 "objectclass=*"

### Unlock User and Reset Password {#CommonLightwaveTasks-UnlockUserandResetPassword}

/opt/vmware/bin/dir-cli password reset --account
accountToChange@example.com --new 'NewAccount!Pass' --login
Administrator@example.com --password 'Admin!Pass'

### Extend User Password Lifetime {#CommonLightwaveTasks-ExtendUserPasswordLifetime}

    ldapmodify -h  -Y SRP -U "administrator@example.com" -w '' https://**localhost**/openidconnect/token

**\
**

**or**

 

curl -k -i -d
"grant\_type=password&username=administrator@**example.com**&password=**MySecret**&scope=openid"
https://localhost/openidconnect/token

 

To scrub all lines not matching token, add:

| sed -e 's/.\*access\_token":"\\(.\*\\)","token\_type".\*/\\1/;tx;d;:x'

### Extend SSO Token Lifetime {#CommonLightwaveTasks-ExtendSSOTokenLifetime}

    ldapmodify -h  -Y SRP -U "administrator@example.com" -w ''  -Y SRP -U "administrator@example.com" -w '' [![](lw-common_files/placeholder-small-file.png){height="150"}ADjoin-Good.cap](https://confluence.eng.vmware.com/download/attachments/193432917/ADjoin-Good.cap?version=1&modificationDate=1487803217000&api=v2){.confluence-embedded-file}

### Verify AD Functionality {#CommonLightwaveTasks-VerifyADFunctionality}

On a joined machine:

 

    /opt/likewise/bin/domainjoin-cli query

    Name = photon-7ckeqbhe

    Domain = SSOLABS.COM

    Distinguished Name = CN=PHOTON-7CKEQBHE,CN=Computers,DC=ssolabs,DC=com

 

The command should show you as joined to a domain. If "Domain = " is
blank, then you are not joined.

 

You should also be able to enumerate AD users with:

    /opt/likewise/bin/lw-enum-users                            
     

                   …

    User info (Level-0):

====================

Name:              SSOLABS\\u193-s-lgs

Uid:               26741279

Gid:               26739201

Gecos:             &lt;null&gt;

Shell:             /bin/sh

Home dir:          /home/local/SSOLABS/u193-s-lgs

### Leave (unjoin) AD domain {#CommonLightwaveTasks-Leave(unjoin)ADdomain}

On a joined machine

    /opt/likewise/bin/domainjoin-cli leave

VMDNS {#CommonLightwaveTasks-VMDNS}
-----

### List Zones {#CommonLightwaveTasks-ListZones}

/opt/vmware/bin/vmdns-cli  list-zone --username administrator --domain
example.com --password 'MySecret'

### List Records {#CommonLightwaveTasks-ListRecords}

/opt/vmware/bin/vmdns-cli list-records --zone example.com --username
administrator --domain example.com --password 'MySecret'

### Add Record {#CommonLightwaveTasks-AddRecord}

Host A:\
/opt/vmware/bin/vmdns-cli add-record --zone example.com --type A
--hostname dc02 --ip 192.0.2.112 --username Administrator --domain
example.com --password 'MySecret'

 

PTR:

/opt/vmware/bin/vmdns-cli  add-record --zone 203.0.113.in-addr.arpa
--type PTR --hostname dc01.testdom.com --ip 192.0.2.58 --server
192.0.2.129 --username Administrator --domain testdom.com --password
'MySecret'

 

SRV:\
/opt/vmware/bin/vmdns-cli add-record --zone LW-TP3.COM --type SRV
--service \_kerberos --protocol tcp --target 192.0.2.107  --priority
1 --weight 1 --port 88 --server 192.168.0.1 --username Administrator
--domain [example.com](http://example.com/){.external-link}
--password 'MySecret'

### Add Fordwarder {#CommonLightwaveTasks-AddFordwarder}

/opt/vmware/bin/vmdns-cli add-forwarder 198.51.100.1 --server localhost
--username administrator --domain example.com --password 'MySecret'

### List Fordwarders {#CommonLightwaveTasks-ListFordwarders}

/opt/vmware/bin/vmdns-cli list-forwarders --server localhost --username
administrator --domain
[example.com](http://example.com/){.external-link} --password
'MySecret'

### Remove Fordwarder {#CommonLightwaveTasks-RemoveFordwarder}

/opt/vmware/bin/vmdns-cli del-forwarder 198.51.100.1 --server localhost
--username administrator --domain
[example.com](http://example.com/){.external-link} --password
'MySecret'


