# 
This tutorial walks you through setting up Contrail Security with Kubernetes with contrail release 5.0.1. This procedure follows a specific demo topology and it's encouraged to use same or similar topology to effectively show case Contrail Security. Modeling of application, creation of tags and security policies is picked as an example to provide the most sought out use case. However users can edit names and policies of their choosing.

# Prerequisite
1. AWS account with access to AWS Marketplace to choose AMI

# Demo Topology

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Topology.png)

# Intent
We'll bring up a 3 tier applications (web, app, db) in Kubernetes environments. Our intention in this use case is to ensure Web > App > DB .By using K8s network policies we'll demonstrate access can be granted or denied based on user intent. 


## Step 1) Bring up CentOS 7.5 EC2 instances on AWS

1. On AWS console select EC2 > Launch Instance > AWS Market Place > Search (centos) > Select CentOS 7 (x86_64)

![](https://github.com/fashaikh7/Images/blob/master/AWS-console-1.png)

2. Select Instance Type "t2.2xlarge" and hit "Configure Instance Details

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Choose-image.png)

3. Edit number of instance to '3' and add "Network", "Subnet" and set "Auto-assign Public IP" to "Enable". Hit "Add Storage" 

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-add-network.png)

4. Edit "Size (GiB)" to "24" and hit "Add Tags"

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-add-Storage.png)

5. (OPTIONAL) Add tags if needed and hit "Configure Security Group"

6. Take the default Security Group settings. We'll add inbound security groups once the instances are "UP"

7. Review the configuration and hit "Launch"

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Launch-EC2.png)

8. You'll be prompted to save your keys to access your instances. Please download the keys as they will be needed to access your instances from your laptop.

## Step 2) Setting up your EC2 instances 

1. Find your EC2 instances by clicking on AWS (top left) > EC2 > Running Instances 

2. Find Public IP address for your instances by clicking on the instance.

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Public-IP.png)

3. Set Inbound Security group to allow all traffic for subnet. Click on the instance and scroll to the left. Hit "CentOS 7 -x86...". Select "Action" and then "Edit inbound rules" from drop down. Based on your subnet, add inbound rules. 

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Security-1.png)

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Security-2.png)

![](https://github.com/fashaikh7/Images/blob/master/CS-AWS-Security-3.png)

4. Repeat step 3 for other 2 instances


## Step 3) Accessing your EC2 instance from laptop

1. Use the following command to access your EC2 instance from laptop

Access Instance

    ssh -i "<your-download-key>".pem centos@<public-ip>

Enable root access to all nodes

    sudo -i
    sudo passwd (create your root password)
    sudo sed -i 's/without-password/yes/g' /etc/ssh/sshd_config
    sudo sed -i 's/PasswordAuthentication/yes/g' /etc/ssh/sshd_config
    sudo sed -i 's/PermitRootLogin/yes/g' /etc/ssh/sshd_config
    service ssh restart

2. Repeat step#1 for all nodes

3. Access your instances with root from your laptop

Access Instance

    ssh root@<public-ip>
    

## Step 4) Contrail Microservices installation with Kubernetes

* Install required/useful tools
```
yum -y install epel-release git ansible net-tools
```

* Clone contrail-ansible-deployer repo
```
git clone https://github.com/Juniper/contrail-ansible-deployer.git
cd contrail-ansible-deployer
```

* Edit config/instances.yaml and fill in appropriate values.
  Here is a sample file for 2 node kubernetes install.

```
Sample config/instances.yaml

global_configuration:
  CONTAINER_REGISTRY: opencontrailnightly
provider_config:
  bms:
   ssh_pwd: <Password>
   ssh_user: root
   ssh_public_key: /root/.ssh/id_rsa.pub
   ssh_private_key: /root/.ssh/id_rsa
   domainsuffix: local
instances:
  bms1:
   provider: bms
   roles:            # Optional.  If roles is not defined, all below roles will be created
      config_database:         # Optional.
      config:                  # Optional.
      control:                 # Optional.
      analytics_database:      # Optional.
      analytics:               # Optional.
      webui:                   # Optional.
      k8s_master:              # Optional.
      kubemanager:             # Optional.
   ip: <BMS1 IP>
  bms2:
   provider: bms
   roles:            # Optional.  If roles is not defined, all below roles will be created
     vrouter:        # Optional.
     k8s_node:       # Optional.
   ip: <BMS2 IP>
contrail_configuration:
  CONTAINER_REGISTRY: opencontrailnightly
  CONTRAIL_VERSION: latest
  KUBERNETES_CLUSTER_PROJECT: {}
```

* Run Configure
```
ansible-playbook -e orchestrator=kubernetes -i inventory/ playbooks/configure_instances.yml
```

* Run Install
```
ansible-playbook -e orchestrator=kubernetes -i inventory/ playbooks/install_k8s.yml
ansible-playbook -e orchestrator=kubernetes -i inventory/ playbooks/install_contrail.yml
```



## Step 2) Create your tags and policies from Kubernetes yaml file
Once we have identified our tags based on our application environment, next steps is to create global tags. For Kubernetes, we can create application, deployment, site and tier tags from the yaml file. 

1. From the Kubernetes master execute the following commands to bring up web, app and db

   kubectl create -f [web-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/web-tier/web-tier-1.yaml)

   kubectl create -f [app-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/app-tier/app-tier-1.yaml)

   kubectl create -f [database-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/database-tier/database-tier-1.yaml)

![](https://github.com/fashaikh7/Images/blob/master/K8PodRunning.png)

Tags created on Contrail:
![web,app,db,db-bms](https://github.com/fashaikh7/Images/blob/master/tags-web-app-db.png)
![site](https://github.com/fashaikh7/Images/blob/master/tags-site.png)
![Application](https://github.com/fashaikh7/Images/blob/master/tag-appHR.png)

2. Apply policies such that web>app, app>db, app>db-bms & web>db-bms

   kubectl create -f [webtoapp.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-web-to-app.yml)

   kubectl create -f [apptodb.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-app-to-db.yml)

   kubectl create -f [policy-web-to-db-bms.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-web-to-db-bms.yml)

   kubectl create -f [policy-app-to-db-bms.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-app-to-db-bms.yml)


![](https://github.com/fashaikh7/Images/blob/master/K8-policiesall-1.png)

Policies created on Contrail:

![](https://github.com/fashaikh7/Images/blob/master/K8-Policies-on-Contrail.png)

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

![](https://github.com/fashaikh7/Images/blob/master/K8-BMS-attachtags.png)

## Step 4) Launching workloads and generating traffic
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

## Step 5) Validate 3 tier-app by accessing web front-end
1. Get the service IP of the web front-end

![](https://github.com/fashaikh7/Images/blob/master/ServiceIP.png)

2. Access the web page with the service IP

![](https://github.com/fashaikh7/Images/blob/master/redmine-front-end.png)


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

1. Got to Monitor> Security> Traffic Groups> * Select "Kube"
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-1.png)

2. Single click on the traffic arc gives session type/port along with policy name
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-2.png)

3. Double click on the traffic arc gives local IP of the application
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-3.png)

4. One can further drill down to find remote IP
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-4.png)

5. Traffic from Kubernetes web pod to DB on BMS
![](https://github.com/fashaikh7/Images/blob/master/k8-web-to-bms.png)

![](https://github.com/fashaikh7/Images/blob/master/k8-web-to-bms-ip.png)

6. Traffic from Kubernetes web pod to app pod on OpenStack
![](https://github.com/fashaikh7/Images/blob/master/k8-web-to-openstack-1.png)

![](https://github.com/fashaikh7/Images/blob/master/k8-web-to-openstack-2.png)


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
          