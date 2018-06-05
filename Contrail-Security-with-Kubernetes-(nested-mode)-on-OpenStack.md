# 
This tutorial walks you through setting up Contrail Security with kubernetes in Contrail release 5.0. This procedure follows a specific demo topology and it's encouraged to use same or similar topology to effectively show case Contrail Security. Modeling of application, creation of tags and security policies is picked as an example to provide the most sought out use case. However users can edit names and policies of their choosing.

# Prerequisite
 - Ensure Contrail is "UP" and running with at least 2 computes and 1 control node.
 - If not already done, please use the following procedure to bring up Contrail in release 5.0 with OpenStack Ocata.[Bringing up Contrail with release 5.0 Kolla Ocata
](https://github.com/Juniper/contrail-ansible-deployer/wiki/Contrail-with-Kolla-Ocata)
 - Following is the instance yaml files used in this demo topology [instance.yaml](https://github.com/fashaikh7/Contrail-Security/blob/master/instances.yaml)
 - Create a OpenStack project by the name of "kube". This is where we'll bring up K8 master and minion on OpenStack

# Demo Topology

![](https://github.com/fashaikh7/Images/blob/master/KubernetesNestedModeTopology.png)


## Step 1) Bringing up Kubernetes Master and Minion Virtual Machines(VMs) on OpenStack

1. Create "kube-net" under project "Kube"
2. Launch 2 VM's in this network using the following VM image
   wget http://10.87.129.3/pxe/Standard/dpdkvm/vin/x-traffic1.qcow2
   
   Note: We can use any Ubuntu 16.04.1 LTS
3. Enable SNAT feature to provide these VM's access to the internet

   ![](https://github.com/fashaikh7/Images/blob/master/EnableSNAT.png)

## Step 2) Create Link Local Service for vRouter Agent

![](https://github.com/fashaikh7/Images/blob/master/Agent%20Link%20Local%20Address.png)

## Step 3) Enable flow aging for port 8082

![](https://github.com/fashaikh7/Images/blob/master/Flow%20aging.png)

## Step 4) Installing Kubernetes on Master VM

Use the following steps to install K8 on the master node:
1. apt-get install -y curl;apt-get install -y apt-transport-https
2. sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
3. sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
4. sudo apt-get update;sudo swapoff -a
5. sudo apt-get install -y kubectl kubelet kubeadm docker-engine
6. sudo vi /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
    - Comment out "#Environment="KUBELET_NETWORK_ARGS=--network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin"
7. sudo systemctl daemon-reload;sudo service kubelet restart
8. kubectl label node <master-node-name> node-role.opencontrail.org/controller=true
9. sudo sysctl -w net.bridge.bridge-nf-call-iptables=1
10. sudo systemctl stop firewalld; sudo systemctl disable firewalld
11. kubeadm init
12. Once "kubeadm init" completes, copy the output which would be like below:

    "kubeadm join 192.168.1.3:6443 --token 0smq4g.7pmg2jqc8arl1uz7 --discovery-token-ca-cert-hash sha256:d92ac0785b1435666d726f4bc54fde58693f87cf91371d9fd553da4a40813650"

13. mkdir -p $HOME/.kube
14. sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
15. sudo chown $(id -u):$(id -g) $HOME/.kube/config
16. Put "sudo chown $(id -u):$(id -g) $HOME/.kube/config” in to bash

    add "sudo chown $(id -u):$(id -g) $HOME/.kube/config”

## Step 5) Installing Kubernetes on Minion VM

1. apt-get install -y curl;apt-get install -y apt-transport-https
2. sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
3. sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
4. sudo apt-get update;sudo swapoff -a
5. sudo apt-get install -y kubectl kubelet kubeadm docker-engine
6. sudo sysctl -w net.bridge.bridge-nf-call-iptables=1
7. sudo systemctl stop firewalld; sudo systemctl disable firewalld
8. kubeadm init
9. Execute the output from Step5).12
   
   "kubeadm join 192.168.1.3:6443 --token 0smq4g.7pmg2jqc8arl1uz7 --discovery-token-ca-cert-hash sha256:d92ac0785b1435666d726f4bc54fde58693f87cf91371d9fd553da4a40813650"

## Validate Kubernetes Cluster is "UP"

![](https://github.com/fashaikh7/Images/blob/master/K8MasterMinionnodesUP.png)


## Step 6) Installing Contrail CNI

1. Clone contrail-container-build repo in any server of your choice.
   git clone https://github.com/Juniper/contrail-container-builder.git
2. Populate common.env file (located in the top directory of the cloned contrail-container-builder repo) with info corresponding to your cluster and environment.
   
   wget https://raw.githubusercontent.com/Juniper/contrail-container builder/master/kubernetes/sample_config_files/common.env.sample.nested_mode

3. cp kubernetes/sample_config_files/common.env.sample.nested_mode common.env 
4. Edit common.env based on your IP's
5. Generate the yaml file as following in your shell:
   
   cd <your contrail-container-build-repo>/kubernetes/manifests
   ./resolve-manifest.sh contrail-kubernetes-nested.yaml  > nested-contrail.yml 
6. kubectl label node k8-master node-role.opencontrail.org/controller=true
7. Ensure /etc/hosts has master and minion IPs correctly set
8. Ensure there are no errors "kubectl apply -f nested-contrail.yml --dry-run"
9. kubectl apply -f nested-contrail.yml

![](https://github.com/fashaikh7/Images/blob/master/K8and%20ContrailUP.png)













## Step 1) Modeling your application
Understanding and defining your environment is perhaps the most important task. This is where we decide what tags to create. In our example we'll have a 3 tier application comprising of web, app & db. This application will have 2 deployments being development and production. This application would be geographically distributed in USA and France. This application (web & app) would like access to LDAP service which normally runs on a bare metal server. For this we'll create another tier tag called AdminAccess. To summarize:

* Application: HR-HCM
* Deployment: Development, Production
* Site: USA, France 
* Tier= web, app, db, AdminAccess

![](https://github.com/fashaikh7/Images/blob/master/OpenStackandBMSwithIPtopology.png)

## Step 2) Create your tags
Once we have defined our tags based on our application environment, next steps is to create global tags from the web-ui. 
1. Go to Configure> Tags> Global tags> +
2. Create the following tags
* Application: HR-HCM
* Deployment: Development, Production
* Site: USA, France 
* Tier= web, app, db, AdminAccess

![](https://github.com/fashaikh7/Images/blob/master/Creating%20Tags.png)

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
          