# Lightwave Directory Command-line Tools

## NAME

    vdcleavefed - remove a Lightwave Directory instance from the federation

## SYNOPSIS

    vdcleavefed [ -h <server name in FQDN> ]
                -u <administrator user name>
                [-w <administrator password>]

## DESCRIPTION

    vdcleavefed removes a Lightwave Partner server from the federation.

    -h  The IP Address or Fully Qualified Hostname of the partner node
        This should be specified if the server is offline

        This argument must not be specified if the current host is being removed
        from the federation, and the server on the current host must be running.

        The server specified as part of this argument must not be running.

    -u  An account with administrator privileges on the domain

    -w  The password to the account.
        The user will be prompted for the password if this argument is not specified.

    This command must be executed on a Lightwave server instance

## EXIT_STATUS

    vdcleavefed exits with 0 on success and >0 on failure

## EXAMPLES

    vdcleavefed -h eng-web-2.mydomain.com -u administrator
