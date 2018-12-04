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

### 5. Do we have any integration with SDSN (Juniper Cyber Security Framework) and vSRX?

#### Answer:
[1. Integration WorkFlow](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-Integration-with-SDSN-(Juniper-Cyber-Security-Platform))
[2. Demo Link](https://www.youtube.com/watch?v=8lFZVx5p2ZY&feature=youtu.be)

### 6. Is Contrail Security really working as Stateful inspection firewall?

#### Answer:
A flow is composed of a 5-tuple. State of a flow is maintained in a vRouter. Some level of statefulness is implemented at the vRouter (for example, we change the state according to TCP flags), but not full statefulness (for example, we don’t look at TCP sequence numbers). All of this is true for Contrail Networking and does not change with Contrail Security TODAY (5.0.2).
 
Contrail Security in 5.0.1 introduces other features, such as (but not only) tag-based security and flow visualization based on tags.

### 7. Can we use Contrail Security in a multi-cloud environment?

#### Answer:
Absolutely! With a single Contrail controller, you can manage/secure multiple applications spread across multiple clouds (Azure, AWS, GCP etc).
[Quick Demo](https://www.youtube.com/watch?v=BJg2hZgKUEM&feature=youtu.be)

### 8. Can we use single policy to manage applications spread across multiple orchestration system like Kubernetes, Mesos, OpenStack ?

#### Answer:
Yes, but keep in mind each orchestration system manages it's own workloads and don't have information about other environments. Only Contrail would know about all the environments so ensure that tags are defined and policy applied accordingly. Below is an example where 3 tier application is spread across 3 environment i.e web(Kubernetes), app (OpenStack VM) and DB(on BMS server).
[1.PoC Details](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes(standalone-mode),-OpenStack-and-Bare-Metal-Server)
[2. Demo#1](https://www.youtube.com/watch?v=5ZEYZkIWd68&feature=youtu.be)
[3. Demo#2](https://www.youtube.com/watch?v=uVI8VsYllVA&feature=youtu.be)


### 9. What's the difference between global and project tags?

#### Answer:
Global tags are those which can be used across all projects. For example a network admin may choose to create global tags and write policy for these tags for the entire cluster. Project scope tags are only visible to project owners to use in their environment.

### 10. In Kubernetes environment, who manages tags and labels?

#### Answer:
Tags are created and managed by kube-manager software component, which uses a bunch of heuristics to determine if a Tag is still relevant in the system. If not, the Tag will be removed from the config. So user interaction is not required w.r.t  Contrail Tags that are created for K8s labels. So no configuration is required from Web UI or API. 

### 11. Does Contrail Security provide some type of encryption ?

#### Answer:
We do have host (compute) to host (compute) encryption to secure traffic.
[Quick Demo](https://www.youtube.com/watch?v=CqbMGX0moNU&feature=youtu.be)

### 12. Where can we find Contrail Security uses case demo videos?

#### Answer:
[All Demo Videos](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-Demo-Videos)

## Configuration Questions

### 1. I don't see session information in my visualization? How do I enable it?

#### Answer:
[Enable Session Export Rate](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-OpenStack-and-Bare-Metal-Server#step-7-enable-session-export-rate)


### 2. Is there 3 tier application example that we can use both for Kubernetes and OpenStack environment?

#### Answer:
[Deploying a 3 tier App on OpenStack VM's](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-OpenStack-and-Bare-Metal-Server#step-5-launching-workloads-and-generating-traffic)

[Deploying a 3 tier App with Kubernetes](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-(nested-mode)-on-OpenStack#step-7-launching-a-3-tier-app-and-apply-policies)

### 3. Can we assign tags to vHost0 interface?

#### Answer:
Yes, Configure> Networking> Default-Project> Ports> * select vHost0

### 4. What is draft mode and how can we enable it?

#### Answer:
Draft mode gives Admins the ability to review a change prior to it being pushed to the system. Once enabled, all policy changes are kept as draft where admins can review and commit.

[Enable Draft mode](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes(standalone-mode),-OpenStack-and-Bare-Metal-Server#step-6-enabling-security-policy-draft-mode)

### 5. What information can I capture from Contrail Security Visualization?

#### Answer:
There is a lot rich data that one can learn about an application via Contrail Security Visualization. Some important ones are flow direction, compliant vs non compliant flows, policy name, session information, local and remote IP's, traffic endpoints and much much more. Here is are some examples:
[1. Capturing Relevant Data](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-(nested-mode)-on-OpenStack#step-11-filtering-and-capturing-relevant-data)
[2. Validation of Traffic Visualization](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-(nested-mode)-on-OpenStack#step-10-validation-of-traffic-via-visualization)


### 6. Where can we find more elaborate list of Kubernetes commands?

#### Answer:
There are great documents online which are very helpful. Here is something I use daily
https://kubernetes.io/docs/reference/kubectl/cheatsheet/

### 7. How can we access overlay IP address, for example contrail-webui or Kubernetes dashboard?


#### Answer:
There are multiple ways but here is the way that I find easiest:
[Access Overlay IP's](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-on-AWS#step-6-accessing-contrail-web-ui-from-firefox-local-browser)

### 8. Where can one find the order in which Kubernetes policies are applied in default K8s APS?

#### Answer:
You find Configure>Global Policies >*Select APS(K8s) >Drop down. FW Policies shown here are ordered.
[Snap shot](https://github.com/fashaikh7/Images/blob/master/K8s%20APS-Policy-Ordering.png)

### 9. How can we setup Kubernetes dashboard?

#### Answer:
[Setting Kubernetes Dashboard](https://github.com/fashaikh7/Contrail-Security/wiki/Demo-Guidelines#setting-up-k8s-dashboard)

### 10. How can we see all policies/FW rules applied on a vrouter port? 

#### Answer:
You can get this information from the web-ui.
1. Monitor> Virtual Routers> Interface > <choose the tap interface>
2. Expand the tap interface and here you’ll see all the policy_set_acl_list

   a. Example: https://github.com/fashaikh7/Images/blob/master/Policy_mapping-6.png

3. You can look at the details of these ACL by going to Monitor> Virtual Routers> ACL

   b. Example: https://github.com/fashaikh7/Images/blob/master/Policy_mapping-1.png
              
Same information is available via introspect port as well
 
1. Once you find the tap interface on the vRouter:

   a. http://<vRouter-IP>:8085/Snh_ItfReq?x=<tap-interface-ID>
   
   b. Example: https://github.com/fashaikh7/Images/blob/master/Policy_mapping-4.png

2. http://<vRouter-IP>:8085/Snh_AclReq?uuid=
   
   a. Example: https://github.com/fashaikh7/Images/blob/master/Policy_mapping-3.png

### 11. How to create an alarm based on a FW rule being hit.

#### Answer:
Below link would be helpful:

[Configure alarms based on the user-visible entities (UVE) data](https://www.juniper.net/documentation/en_US/contrail5.0/topics/concept/analytics-user-alarms-log-statistics.html)
