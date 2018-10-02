# 
This tutorial walks you through setting up Contrail Security with kubernetes(nested mode) in Contrail release 5.0. This procedure follows a specific demo topology and it's encouraged to use same or similar topology to effectively show case Contrail Security. Modeling of application, creation of tags and security policies is picked as an example to provide the most sought out use case. However users can edit names and policies of their choosing. 

Note: In this use case, user will create tags and policies via kubernetes yaml files. The label constructs in kubernetes will be converted to contrail tags by kube-manager.

# Prerequisite
 - Ensure Contrail is "UP" and running with at least 2 computes and 1 control node.
 - If not already done, please use the following procedure to bring up Contrail in release 5.0 with OpenStack Ocata.[Bringing up Contrail with release 5.0 Kolla Ocata
](https://github.com/Juniper/contrail-ansible-deployer/wiki/Contrail-with-Openstack-Kolla)
 - Following is the instance yaml files used in this demo topology [instance.yaml](https://github.com/fashaikh7/Contrail-Security/blob/master/instances.yaml)
 - Create an OpenStack project by the name of "Kube". This is where we'll bring up K8 master and minion on OpenStack

# Demo Topology

![](https://github.com/fashaikh7/Images/blob/master/KubernetesNestedModeTopology.png)


## Step 1) Bringing up Kubernetes Master and Minion Virtual Machines(VMs) on OpenStack

1. Create "kube-net" under project "Kube"
2. Launch 2 VM's in this network using the following VM image
```   
   wget http://10.87.129.3/pxe/Standard/dpdkvm/vin/x-traffic1.qcow2
```   
   Note: We can use any Ubuntu 16.04.1 LTS
3. Enable SNAT feature to provide these VM's access to the internet

   ![](https://github.com/fashaikh7/Images/blob/master/EnableSNAT.png)

Note: In order for overlay to communicate with fabric, assign same RT (example 65000:100) to both virtual networks. This will provide access for all OpenStack VM's to the fabric. Please note this should not be standard practice and should only be used for POC's. 

## Step 2) Create Link Local Service for vRouter Agent

![](https://github.com/fashaikh7/Images/blob/master/Agent%20Link%20Local%20Address.png)

## Step 3) Enable flow aging for port 8082

![](https://github.com/fashaikh7/Images/blob/master/Flow%20aging.png)

## Step 4) Installing Kubernetes on Master VM

Use the following steps to install K8 on the master node:
```
1. apt-get install -y curl;apt-get install -y apt-transport-https
```
```
2. sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```
```
3. sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
```
```
4. sudo apt-get update;sudo swapoff -a
```
```
5. sudo apt-get install -y kubectl kubelet kubeadm docker-engine
```
```
6. sudo vi /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
```
    - Comment out 
```
"#Environment="KUBELET_NETWORK_ARGS=--network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin"

   Note: In Kubernetes v1.11.0, edit "/var/lib/kubelet/kubeadm-flags.env". Should look like below

   KUBELET_KUBEADM_ARGS=--cgroup-driver=cgroupfs

```
```
7. sudo systemctl daemon-reload;sudo service kubelet restart
```
```
8. kubectl label node <master-node-name> node-role.opencontrail.org/controller=true
```
```
9. sudo sysctl -w net.bridge.bridge-nf-call-iptables=1
```
```
10. sudo systemctl stop firewalld; sudo systemctl disable firewalld
```
```
11. kubeadm init
```
```
12. Once "kubeadm init" completes, copy the output which would be like below:
```
```
    "kubeadm join 192.168.1.3:6443 --token 0smq4g.7pmg2jqc8arl1uz7 --discovery-token-ca-cert-hash sha256:d92ac0785b1435666d726f4bc54fde58693f87cf91371d9fd553da4a40813650"
```
```
13. mkdir -p $HOME/.kube
```
```
14. sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```
```
15. sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
```
16. Put "sudo chown $(id -u):$(id -g) $HOME/.kube/config” in to bash (vi ~/.bashrc)

    add "sudo chown $(id -u):$(id -g) $HOME/.kube/config”
```
## Step 5) Installing Kubernetes on Minion VM
```
1. apt-get install -y curl;apt-get install -y apt-transport-https
```
```
2. sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
```
```
3. sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
```
```
4. sudo apt-get update;sudo swapoff -a
```
```
5. sudo apt-get install -y kubectl kubelet kubeadm docker-engine
```
```
6. sudo sysctl -w net.bridge.bridge-nf-call-iptables=1
```
```
7. sudo systemctl stop firewalld; sudo systemctl disable firewalld
```
```
8. Execute the output from Step5).12
```
```   
   "kubeadm join 192.168.1.3:6443 --token 0smq4g.7pmg2jqc8arl1uz7 --discovery-token-ca-cert-hash sha256:d92ac0785b1435666d726f4bc54fde58693f87cf91371d9fd553da4a40813650"
```
## Validate Kubernetes Cluster is "UP"

![](https://github.com/fashaikh7/Images/blob/master/K8MasterMinionnodesUP.png)


## Step 6) Installing Contrail CNI

1. Clone contrail-container-build repo in any server of your choice.
```   
   git clone https://github.com/Juniper/contrail-container-builder.git
```
2. Populate common.env file (located in the top directory of the cloned contrail-container-builder repo) with info corresponding to your cluster and environment.
```   
   wget https://raw.githubusercontent.com/Juniper/contrail-container builder/master/kubernetes/sample_config_files/common.env.sample.nested_mode
```
```
3. cp kubernetes/sample_config_files/common.env.sample.nested_mode common.env 
```
4. Edit common.env based on your IP's. Make you change the project name to "Kube" as shown below
```   
   KUBERNETES_CLUSTER_NETWORK="{'domain': 'default-domain', 'project': 'Kube', 'name': 'kube-net'}"
```
5. Generate the yaml file as following in your shell:
```   
   cd <your contrail-container-build-repo>/kubernetes/manifests
   ./resolve-manifest.sh contrail-kubernetes-nested.yaml  > nested-contrail.yml 
```
```
6. kubectl label node k8-master node-role.opencontrail.org/controller=true
```
```
7. Ensure /etc/hosts has master and minion IPs correctly set
```
```
8. Ensure there are no errors "kubectl apply -f nested-contrail.yml --dry-run"
```
```
9. kubectl apply -f nested-contrail.yml
```
![](https://github.com/fashaikh7/Images/blob/master/K8and%20ContrailUP.png)


   Note: Core dns will get ip from docker bridge network. To get IP from CNI, simply delete the pod and it'll then 
         get IP from CNI
```         
         #kubectl delete pods -n kube-system coredns-78fcdf6894-kf2dv 
```
## Step 7) Launching a 3 tier App and apply policies
Next we'll launch the 3 tier application to generate traffic 

1. From the Kubernetes master execute the following commands to bring up web, app and db

   kubectl create -f [web-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/web-tier/web-tier-1.yaml)

   kubectl create -f [app-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/app-tier/app-tier-1.yaml)

   kubectl create -f [database-tier-1.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/3tierApp/database-tier/database-tier-1.yaml)

![](https://github.com/fashaikh7/Images/blob/master/K8PodRunning.png)

2. Apply policies such that web>app & app>db 

   kubectl create -f [webtoapp.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-web-to-app.yml)

   kubectl create -f [apptodb.yml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/policy-app-to-db.yml)

![](https://github.com/fashaikh7/Images/blob/master/K8NetPol.png)

3. Validate policies on Contrail web-ui

![](https://github.com/fashaikh7/Images/blob/master/PoliciesOnContrail-1.png)

## Step 8) Validate 3 tier-app by accessing web front-end
1. Get the service IP of the web front-end

![](https://github.com/fashaikh7/Images/blob/master/ServiceIP.png)

2. Access the web page with the service IP

![](https://github.com/fashaikh7/Images/blob/master/redmine-front-end.png)


## Step 9) Enable Session Export Rate
Contrail security visualization relies on session statistics which by default are disabled. The knob can be enabled by the following step:

1. Go to Configure> Forwarding Options> Edit
2. Set "Session Export Rate/secs" to "-1"

![](https://github.com/fashaikh7/Images/blob/master/SetSessionExportRate.png)


## Step 10) Validation of Traffic via Visualization
Visualization is perhaps the most important pillar of Contrail Security. This gives detailed view of all traffic (tagged or untagged) on the cluster and helps administrators identify compliant and non-compliant flows. 

1. Got to Monitor> Security> Traffic Groups> * Select "Kube"
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-1.png)

2. Single click on the traffic arc gives session type/port along with policy name
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-2.png)

3. Double click on the traffic arc gives local IP of the application
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-3.png)

4. One can further drill down to find remote IP
![](https://github.com/fashaikh7/Images/blob/master/Visualization-K8-4.png)


## Step 11) Filtering and capturing relevant data
There is lots of good information that can be gathered by applying filters and knowing where to get application data when you need it. Everything is very intuitive but in this section we'll show some snapshots.

1. Security Dashboard gives you top applications on your system along with allow/deny ACL hits and top VMI's
![](https://github.com/fashaikh7/Images/blob/master/SecurityDashboard.png)

2. Time range filter allows you to gather historic data
![](https://github.com/fashaikh7/Images/blob/master/CapturingHistoricData.png)

3. Filtering for your environment (site, deployment, tier etc)
![](https://github.com/fashaikh7/Images/blob/master/FilteringForGranularity.png)

4. Getting end point statistics
![](https://github.com/fashaikh7/Images/blob/master/EndpointStatistics.png)
          