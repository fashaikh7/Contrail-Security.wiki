### 1. Where can we find Contrail Security solution details?

### Answer:  
    [](https://github.com/Juniper/contrail-specs/blob/master/fw_security_enhancements.md)

### 2. If ACL is created in one direction, what is setup for the return connection?
Example:

ACL = src 0.0.0.0 port “high” dst 2.2.2.2 port 80
Connection src 1.1.1.1 port 10000 dst 2.2.2. port 80
 
is the return ACL created open or on a per connection basis.
i.e. src 2.2.2.2 port 80 dst 1.1.1.1 port 0-65535
or src 2.2.2.2 port 80 dst 1.1.1.1 port 10000 

### Answer: 
    Contrail security is session based, hence it creates reverse flow automatically, user doesn’t have to add explicit rule for reverse traffic. The return ACL is created per flow, dynamically at the vrouter.

---> or src 2.2.2.2 port 80 dst 1.1.1.1 port 10000

This one if the syn packet of the flow has src port 10000.


### 3. Do we support Logging of connections? 

### Answer: 
    We do have option to configuration SLO (secure logging objects) objects with an association to security policy /rules

### 4. Can we configure or is there a default stateful flow timeout

### Answer: 
    There is a configuration option available for ‘flow aging ‘ at Global Configuration/Flow Aging tab.
