You can reduce parsing by grouping updates with the same attributes.
## USAGE
Using examples/mrt2exabgp.py, you can convert to ExaBGP API format (grouping with the same attributes) .  
**Optional arugments is here:**  
**-G:** convert to ExaBGP API format (grouping with the same attributes)    
**-G [NUM]:** convert to ExaBGP API format (grouping with the same attributes by specifying a route unit)
## EXAMPLE
Create ExaBGP configuration: `vim /etc/exabgp_grouping_api.conf`  
Example here (please fix this configuration to your network):

    group full_route {
        neighbor 127.0.0.1 {
            router-id 127.0.0.2;
            local-address 127.0.0.2;
            local-as 64512;
            peer-as 65000;
            graceful-restart;

            process mrtparse {
                run /usr/bin/pypy ~/mrtparse/example/mrt2exabgp.py -4 192.168.1.254 -G 100000 ~/Downloads/latest-bview.gz;
            }
        }
    }

RunExaBGP:

    $ /usr/bin/exabgp /etc/exabgp_grouping_api.conf