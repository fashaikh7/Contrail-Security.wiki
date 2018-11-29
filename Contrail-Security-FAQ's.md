## Feature/Capability Questions

### 1. Where can we find Contrail Security solution details?

#### Answer:  
[Solution Details](https://github.com/Juniper/contrail-specs/blob/master/fw_security_enhancements.md)

### 2. If ACL is created in one direction, what is setup for the return connection?
#### Answer: 
Contrail security is session based, hence it creates reverse flow automatically, user doesn’t have to add explicit rule for reverse traffic. The return ACL is created per flow, dynamically at the vrouter.

### 3. Do we support Logging of connections? 

#### Answer: 
We do have option to configuration SLO (secure logging objects) objects with an association to security policy /rules

### 4. Can we configure or is there a default stateful flow timeout?

#### Answer: 
There is a configuration option available for ‘flow aging ‘ at Global Configuration/Flow Aging tab.


## Configuration Questions

### 1. I don't see session information in my visualization? How do I enable it?

#### Answer:
[Enable Session Export Rate](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-OpenStack-and-Bare-Metal-Server#step-7-enable-session-export-rate)


