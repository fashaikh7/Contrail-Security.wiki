# 
This tutorial walks you through setting up Contrail Security with Kubernetes (standalone mode), OpenStack and BMS in Contrail release 5.0. This procedure follows a specific demo topology and it's encouraged to use same or similar topology to effectively show case Contrail Security. Modeling of application, creation of tags and security policies is picked as an example to provide the most sought out use case. However users can edit names and policies of their choosing.

# Prerequisite
1. Ensure Contrail is "UP" and running with at least 2 nova computes, 1 BMS, 1 master, 1 minion and 1 control node.
2. If not already done, please use the following procedure to bring up Contrail in release 5.0 with OpenStack Ocata.[Bringing up Contrail with release 5.0 Kolla Ocata
](https://github.com/Juniper/contrail-ansible-deployer/wiki/Contrail-with-Kolla-Ocata)
3. To install Contrail CNI on K8 (https://github.com/Juniper/contrail-controller/wiki/Installing-Contrail-CNI-on-Kubernetes)
4. [K8 instance.yaml example](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/K8-instance.yaml)
5. Create two OpenStack projects HR-DEV, HR-Prod & Kube. Set security group such that workloads are able to talk across projects.
6. To ensure connectivity across all networks, we'll use RT 65000:100 for all networks along with fabric-ip.

# Demo Topology

![](https://github.com/fashaikh7/Images/blob/master/K8-Topology-1.png)

# Intent
Our intention in this use case is to ensure that web>app>db across different environments namely OpenStack and Kubernetes. We'll bring up a 3 tier applications (web>app>db) in Kubernetes and OpenStack environments. By using K8s network policies we'll demonstrate access can be granted or denied based on user intent. 

![](https://github.com/fashaikh7/Images/blob/master/K8-Intent-1.png)

## Match on site

![](https://github.com/fashaikh7/Images/blob/master/K8-match-site-1.png)

## Match on site and deployment

![](https://github.com/fashaikh7/Images/blob/master/K8-match-site-deployment-1.png)

 

## Step 1) Modeling your application
Understanding and defining your environment is perhaps the most important task. This is where we decide what tags to create. In our example we'll have a 3 tier application comprising of web, app & db. This application will have 2 deployments being development and production. This application would be geographically distributed in USA, China and France. This application (web & app) would like access to LDAP DB service which normally runs on a bare metal server. For this we'll create another tier tag called db-bms. To summarize:

* Application: HR-App-1
* Deployment: development, production
* Site: USA, France, China 
* Tier= web, app, db, db-bms


## Step 2) Create your tags and policies from Kubernetes yaml file
Once we have identified our tags based on our application environment, next steps is to create global tags. For Kubernetes, we can create application, deployment, site and tier tags from the yaml file. 

1. From the Kubernetes master execute the following commands to bring up web, app and db

   kubectl create -f [web-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/web-tier/web-tier-1.yaml)

   kubectl create -f [app-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/app-tier/app-tier-1.yaml)

   kubectl create -f [database-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/database-tier/database-tier-1.yaml)

![](https://github.com/fashaikh7/Images/blob/master/K8PodRunning.png)

2. Apply policies such that web>app, app>db, app>db-bms & web>db-bms

   kubectl create -f [webtoapp.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-web-to-app.yml)

   kubectl create -f [apptodb.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-app-to-db.yml)

   kubectl create -f [policy-web-to-db-bms.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-web-to-db-bms.yml)

   kubectl create -f [policy-app-to-db-bms.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-app-to-db-bms.yml)


![](https://github.com/fashaikh7/Images/blob/master/K8-policiesall-1.png)

## Step 3) Association of tags to OpenStack environment
Since Kubernetes does not have visibility nor manages OpenStack environment, we will need to apply the tags created to OpenStack environment.

1. Go to Infrastructure> Project settings> tags (*Select project HR-Dev)
2. Assign Application, Site and Deployment tags as shown below
![](https://github.com/fashaikh7/Images/blob/master/HR-DEV.png) 
3. Repeat step #1-2 for project HR-Prod 
![](https://github.com/fashaikh7/Images/blob/master/HR-Prod.png)
4. Create IPAM for virtual network webvn, appvn and dbvn along with vDNS for each project
5. Create virtual networks webvn, appvn and dbvn for each project (HR-Dev & HR-Prod) and assign appropiate tier tags. Assign same RT 63000:123 for all virtual networks to enable default allow all behavior.

![](https://github.com/fashaikh7/Images/blob/master/K8-networks-OpenStack.png)

6. Attach db-bms tag to bare metal server: Configure> Networking> Default-Project> Ports> * select vHost0

![](https://github.com/fashaikh7/Images/blob/master/BMS-TAG.png)

## Step 5) Launching workloads and generating traffic
Next we'll launch the 3 tier application to generate traffic. 
1. Launch 3 VM's in each project 
![](https://github.com/fashaikh7/Images/blob/master/OpenStack-Projects-VMs.png)
2. Install docker on each VM and launch the 3 tier application by following below steps:

### TIER-1

Database (MYSQL)

    docker run -itd --name database --net=host -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=redmine savvythru/three-tier-database

### TIER-2

Web (REDMINE)

    docker run -itd --name app --net=host -e REDMINE_DB_MYSQL=<database-tier-ip-address> -e REDMINE_DB_PASSWORD=secret savvythru/three-tier-frontend

### TIER-3

Proxy (NGINX)

    docker run -itd --name web --net=host -e REDMINE_SVC=<web-tier-ip-address> -e REDMINE_SVC_PORT=3000 savvythru/three-tier-proxy

Note: If you'd not like to install 3 tier application on OpenStack VM's then you can run the following quick script to [Generate_traffic](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/Generate_traffic.sh)









1. Go to Configure> Tags> Global tags> +
2. Create the following tags
* Application: HR-HCM
* Deployment: Development, Production
* Site: USA, France 
* Tier= web, app, db, AdminAccess

![](https://github.com/fashaikh7/Images/blob/master/Topology-all-2.png)

## Step 3) Writing policies
Based on your application needs, we allow different tiers access by writing contrail firewall policies. These policies can comprise of simple but powerful constructs like service and address groups. Service group is a group of protocol and ports where as address group is collection of common CIDR's. In an event of an update, users can change once and these groups naturally gets applied to all policies using these constructs. This makes managing policies much easier. We'll now create application policy set and write rules for our 3 tier application. 

1. Go to Configure> Security> Global Policies> +
2. Create Application Policy Set (APS) and select application tag as "HR-HCM"
![](https://github.com/fashaikh7/Images/blob/master/Aplication%20Policy%20Set.png)
3. Create service group to allow tcp, udp and icmp traffic for each tier.
![](https://github.com/fashaikh7/Images/blob/master/ServiceGroups.png)
4. Write the following policies
   - web > app
   - app > db
   - web <> AdminAccess
   - app <> AdminAccess
![](https://github.com/fashaikh7/Images/blob/master/Policies-1.png)

## Step 4) Association of tags to Contrail objects
For the policies to take effect, last step is to associate tags to contrail objects. These can be attached at the project, virtual network or virtual machine interface (VMI) level. The hierarchy is such that more granular takes precedence. 
1. Go to Infrastructure> Project settings> tags (*Select project HR-Dev)
2. Assign Application, Site and Deployment tags as shown below
![](https://github.com/fashaikh7/Images/blob/master/AssigningTagstoProjects.png) 
3. Repeat step #1-2 for project HR-Prod 
4. Create IPAM for virtual network webvn, appvn and dbvn along with vDNS for each project
5. Create virtual networks webvn, appvn and dbvn for each project (HR-Dev & HR-Prod) and assign appropiate tier tags. Assign same RT 63000:123 for all virtual networks to enable default allow all behavior.

![](https://github.com/fashaikh7/Images/blob/master/Creating%20networks.png)

6. Attach AdminAccess tag to bare metal server: Configure> Networking> Default-Project> Ports> * select vHost0

![](https://github.com/fashaikh7/Images/blob/master/BMS-TAG.png)

## Step 5) Launching workloads and generating traffic
Next we'll launch the 3 tier application to generate traffic. 
1. Launch 3 VM's in each project 
![](https://github.com/fashaikh7/Images/blob/master/OpenStack-Projects-VMs.png)
2. Install docker on each VM and launch the 3 tier application by following below steps:

### TIER-1

Database (MYSQL)

    docker run -itd --name database --net=host -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=redmine savvythru/three-tier-database

### TIER-2

Web (REDMINE)

    docker run -itd --name app --net=host -e REDMINE_DB_MYSQL=<database-tier-ip-address> -e REDMINE_DB_PASSWORD=secret savvythru/three-tier-frontend

### TIER-3

Proxy (NGINX)

    docker run -itd --name web --net=host -e REDMINE_SVC=<web-tier-ip-address> -e REDMINE_SVC_PORT=3000 savvythru/three-tier-proxy

Note: If you'd not like to install 3 tier application on OpenStack VM's then you can run the following quick script to [Generate_traffic](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/Generate_traffic.sh)

## Step 6) Enabling Security Policy Draft mode 
In Contrail release 5.0, draft mode feature has been introduced which allows administrator to review a policy before if can be committed. By default this feature is disabled and can be enabled via the following:

1. Go to Configure> Security> Security policy> Security Policy Draft (* check)
![](https://github.com/fashaikh7/Images/blob/master/Enable-Draft-Mode.png)

## Step 7) Enable Session Export Rate
Contrail security visualization relies on session statistics which by default are disabled. The knob can be enabled by the following step:

1. Go to Configure> Forwarding Options> Edit
2. Set "Session Export Rate/secs" to "-1"
![](https://github.com/fashaikh7/Images/blob/master/SetSessionExportRate.png)

## Step 8) Validation of Traffic via Visualization
Visualization is perhaps the most important pillar of Contrail Security. This gives detailed view of all traffic (tagged or untagged) on the cluster and helps administrators identify compliant and non-compliant flows. 

1. Got to Monitor> Security> Traffic Groups> * Select "all-project"
![](https://github.com/fashaikh7/Images/blob/master/Visualization-1.png)

2. Single click on the traffic arc gives session type/port along with policy name
![](https://github.com/fashaikh7/Images/blob/master/Visualization-2.png)

3. Double click on the traffic arc gives local IP of the application
![](https://github.com/fashaikh7/Images/blob/master/Visualization-3.png)

4. One can further drill down to find remote IP
![](https://github.com/fashaikh7/Images/blob/master/Visualization-4.png)

5. Update policy by matching on deployment for web & app traffic
![](https://github.com/fashaikh7/Images/blob/master/Policies-2.png)

6. Re-run traffic [Generate_traffic](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/Generate_traffic.sh)

7. Traffic from web-dev can no longer access app-prod
![](https://github.com/fashaikh7/Images/blob/master/Visualization-5-deny.png)

Note: Implicit deny means any traffic for which we don't a rule configured. 


## Step 9) Filtering and capturing relevant data
There is lots of good information that can be gathered by applying filters and knowing where to get application data when you need it. Everything is very intuitive but in this section we'll show some snapshots.

1. Security Dashboard gives you top applications on your system along with allow/deny ACL hits and top VMI's
![](https://github.com/fashaikh7/Images/blob/master/SecurityDashboard.png)

2. Time range filter allows you to gather historic data
![](https://github.com/fashaikh7/Images/blob/master/CapturingHistoricData.png)

3. Filtering for your environment (site, deployment, tier etc)
![](https://github.com/fashaikh7/Images/blob/master/FilteringForGranularity.png)

4. Getting end point statistics
![](https://github.com/fashaikh7/Images/blob/master/EndpointStatistics.png)
          