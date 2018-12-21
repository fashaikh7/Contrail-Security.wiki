This tutorial walks you through steps to install contrail  via Helm charts with Kubernetes cluster. This document is not a replacement for official documentation. This procedure follows a specific demo topology and it's encouraged to use same or similar topology to effectively show case Contrail Security. Modeling of application, creation of tags and security policies is picked as an example to provide the most sought out use case. However users can edit names and policies of their choosing.

In this PoC, I'll be covering the entire installation process so sit back, relax and follow along.

# Prerequisite
1. HW requirements:
 - 3 physical server (or you could run on AWS as well)
 - Ubuntu (16.04.2 LTS) kernel: 4.4.0-62-generic
 - 64GB RAM
 - 256 GB HD
 - 8 core
** You could use CentOS 7.5 and kernel: 3.10.0-862.el7.x86_64. This would work as well but for this PoC, I am using Ubuntu.

2. Make sure your ntp service is UP and time for all the nodes is in sync. 

[Example of ntp.conf](https://github.com/fashaikh7/Contrail-Security/blob/master/ntp.conf)


# Demo Topology

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-Topology.png)


# Intent
To deploy Contrail via HELM on top of Kubernetes and then bring up a real world application (3 tier-app) and show case Contrail Security. We'll do the following:

1. Install Kubernetes
2. Install Helm 
3. Deploy Contrail-CNI via Helm
4. Deploy Contrail-Web-UI via Helm
5. Deploy 3 tier Application via Helm
6. Application backend scaling, rollback & version control via Helm



# 1. Install Kubernetes on Ubuntu-16.04 hosts

Please refer to the following procedure to install Kubernetes on CentOS 7.5 hosts [here](https://github.com/fashaikh7/Contrail-Security/wiki/Installing-Kubernetes-on-CentOS-hosts)

## Installing Kubernetes on Master node

1. Prepare the node by running the following pre-requisites
```
swapoff -a
sudo apt-get update
sudo apt-get install -y curl software-properties-common apt-transport-https
```

2. Install Docker
```
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
sudo apt-get install -y docker-ce # Install docker
sudo service docker status  # Verify that docker service is running
```

3. Add Kubernetes repo
```
sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
```
4. Install Kubernetes components
```
sudo apt-get install -qy kubelet=1.11.0-00 kubectl=1.11.0-00 kubeadm=1.11.0-00
```
5. Config kubeadm if NodePort service is needed.(OPTIONAL)

   [Kube-proxy config](install/nodeport-kube-proxy-setup.md)

6. Create K8s cluster

  If kubeadm was configured for nodeport (via step 5):
```
kubeadm init --config config.yaml
```
  else
```
kubeadm init
```
7. Once "kubeadm init" completes, save the "join" command that will be printed on the shell, to a file of your choice. This will be needed to add new nodes to your cluster.

```
example:
"kubeadm join 192.168.1.3:6443 --token 0smq4g.7pmg2jqc8arl1uz7 --discovery-token-ca-cert-hash sha256:d92ac0785b1435666d726f4bc54fde58693f87cf91371d9fd553da4a40813650"
```
8. Run the following commands to initially kubernetes command line
```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

9. Disable firewalld
```
sysctl -w net.bridge.bridge-nf-call-iptables=1
systemctl stop firewalld; systemctl disable firewalld
```

10. Disable networking on Master if desired. (OPTIONAL)

  Disabling networking on the master will result not workloads not being scheduled on the master node.

   For kubeadm version >= 1.11

  ```
  a. sudo vi /var/lib/kubelet/kubeadm-flags.env

  b. Remove the following 3 arguments from KUBELET_KUBEADM_ARGS variable:
          --cni-bin-dir=/opt/cni/bin
          --cni-conf-dir=/etc/cni/net.d
          --network-plugin=cni

  c. Restart kubelet Service

      systemctl enable kubelet && systemctl start kubelet
  ```

  For kubeadm version < 1.11

  ```
  a. sudo vi /etc/systemd/system/kubelet.service.d/10-kubeadm.conf

  b. Comment out

  "#Environment="KUBELET_NETWORK_ARGS=--network-plugin=cni --cni-conf-dir=/etc/cni/net.d --cni-bin-dir=/opt/cni/bin"
  sudo systemctl daemon-reload;sudo service kubelet restart

  c. Restart kubelet Service

     systemctl enable kubelet && systemctl start kubelet
  ```

## Installing Kubernetes on Compute (k8s slave/minion) nodes

  1. Prepare the node by running the following pre-requisites
  ```
  swapoff -a
  sudo apt-get update
  sudo apt-get install -y curl software-properties-common apt-transport-https
  ```

  2. Install Docker
  ```
  sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
  sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
  sudo apt-get update
  sudo apt-get install -y docker-ce # Install docker
  sudo service docker status  # Verify that docker service is running
  ```

  3. Add Kubernetes repo
  ```
  sudo curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
  sudo echo "deb http://apt.kubernetes.io/ kubernetes-xenial main" > /etc/apt/sources.list.d/kubernetes.list
  sudo apt-get update
  ```
  4. Install Kubernetes components
  ```
  sudo apt-get install -qy kubelet=1.11.0-00 kubectl=1.11.0-00 kubeadm=1.11.0-00
  ```
  5. Disable firewalld
  ```
  sysctl -w net.bridge.bridge-nf-call-iptables=1
  systemctl stop firewalld; systemctl disable firewalld
  ```

  6. Join the Master node

  Copy paste the "join" command you saved from Step-7 of instructions for installation of K8s on master.
  ```
  "kubeadm join 192.168.1.3:6443 --token 0smq4g.7pmg2jqc8arl1uz7 --discovery-token-ca-cert-hash sha256:d92ac0785b1435666d726f4bc54fde58693f87cf91371d9fd553da4a40813650"
  ```

## Creating Kubernetes Registry (optional)

This is needed in order to download Contrail containers from hub.juniper.net.

  ```
  kubectl create secret docker-registry contrail-registry --docker-server=hub.juniper.net/contrail --docker-username=<your username> --docker-password=<your password> --docker-email=<your-email> -n kube-system
  ```

** In my case, I am pulling GA'ed release from hub.juniper.net. If you don't have the right credentials then you can use open contrail nightly builds.

## Validate Kubernetes is "UP" 
  ```
  kubectl get nodes
  ```
![](https://github.com/fashaikh7/Images/blob/master/kubernetes-nodes-helm.png)


# 2. Installing Helm on master node

  1. Install Helm
  ```
  curl https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/get_helm.sh > get_helm.sh
  chmod 700 get_helm.sh
  ./get_helm.sh
  ``` 

  2. Run Helm with host networking
  
  We'll run Helm with host networking. This means tiller will run with host networking and not overlay networking. 
  This gives us the ability to deploy contrail repeatedly.
  ```
  helm init --node-selectors="app=helm" --net-host
  ```
  3. Label the master node 
  
  ```
  kubectl get nodes    //Get the name of the master node
  kubectl label nodes <name of master-node> app=helm
  ```
  4. Set correct permissions (Optional)
  If your using helm "v2.11.0", then you might encounter permissions issue. Below is how to get pass it:
  ```
  kubectl create serviceaccount --namespace kube-system tiller
  kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube- 
  system:tiller
  kubectl patch deploy --namespace kube-system tiller-deploy -p '{"spec":{"template":{"spec": 
  {"serviceAccount":"tiller"}}}}'      
  ```
  5. Update toleration 
  ```
  kubectl edit deploy tiller-deploy -n kube-system
  ```
  Add the following after line 91
  ```
      tolerations:
      - effect: NoSchedule
        key: node-role.kubernetes.io/master
        operator: Exists
      - effect: NoSchedule
        key: node.kubernetes.io/not-ready
        operator: Exists
   ```
   Save and exit

## Validate Helm is "UP
  ```
  helm list
  kubectl get pods -n kube-system -o wide | grep tiller
  ```

![](https://github.com/fashaikh7/Images/blob/master/tiller-validation.png)

** Make sure, tiller is running on the host network.



# 3. Deploy Contrail-CNI via Helm

  1. Git clone repo
  ```
  git clone https://github.com/fashaikh7/Contrail-Helm
  cd Contrail-Helm/contrail-helm
  ```
  2. Edit "contrail-cni/values.yaml" based on your IP address 
  ```
  #Kubernetes Master Node IP - This is where Kubernetes Api runs
  masternode: "10.102.44.41"
  #Kubernetes Api port. By default it's "6443". Please change if needed
  k8ApiPort: "6443"
  #Kubernetes Service Subnet.
  k8ServiceSubnet: "10.0.0.0/24"
  ```
  ** You can parameterize based on your requirement. Since this is a simple installation procedure, most things are defaults

  3. Validate pods in kube-system namespace
  ```
  kubectl get pods -n kube-system -o wide
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-kube-system-output-1.png)

  ** It's ok at this point for coredns and kubernestes-dashboard to be in "ContainerCreating", as they require an overlay IP and so far we have not brought up contrail-cni

  4. Deploy contrail-cni (config, control, analytics, vRouter) helm chart
  ```
  helm install ./contrail-cni/
  ```
  ** It'll take around 3-4 minutes for containers to be downloaded on to your machine and contrail-cni to come up.
  ```
  helm list
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-1.png)
 
  5. Validate contrail-cni
  ```
  kubectl get pods -n kube-system -o wide
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-kube-system-output-2.png)

 ** Coredns and kubenetes-dashboard should now get overlay IP addresses


# 4. Deploy Contrail-Webui via Helm

In contrail release 5.0.2, we could ONLY separate contrail-webui from the rest of contrail services. I choose to make contrail-webui a separate deployment as some users or customers might not be interested in web-ui.
  1. Deploy contrail-web-ui
  ```
  helm install ./contrail-web-ui/
  helm list
  ```

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-2.png)

  2. Validate web-ui is "UP"
  ```
  kubectl get pods -n kube-system -o wide | grep contrail-controller-web
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-kube-system-output-3.png)
  Contrail web-ui

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-Contrail-webui-output-1.png)

** If your contrail-webui IP is on control data network or if your running this PoC on AWS, then you can use the below procedure to access the webui

[Accessing webui via Firefox proxy](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-on-AWS#step-6-accessing-contrail-web-ui-from-firefox-local-browser)


# 5. Deploy 3 tier-app via Helm
We'll deploy a 3 tier-app which I have used in all my other PoCs for Contrail Security. However, as you'll see we'll have some fun with it (upgrade, scale, version control etc..) because we are using Helm to deploy it.

  1. Deploy 3 tier-app
  ```
  helm install ./3-tier-app/
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-3.png)

  2. Validate 3 tier-app
  ```
  kubectl get pods --show-labels -o wide || true && kubectl get service --all-namespaces || true && kubectl get netpol --all-namespaces || true && kubectl get ingress
  ```

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-kube-system-output-4.png)


  3. Validate 3 tier-app by accessing web front-end

  a. Get the service IP of the web front-end

Run the following command

```
kubectl get pods --show-labels -o wide || true && kubectl get service --all-namespaces || true && kubectl get netpol --all-namespaces
```

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-kube-system-output-4.png)


  b. Access the web page via ingress IP

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-redmine-ingress.png)


  c. Enabling session export rate 
Contrail security visualization relies on session statistics which by default are disabled. The knob can be enabled by the following step:

      1. Go to Configure> Forwarding Options> Edit
      2. Set "Session Export Rate/secs" to "-1"
![](https://github.com/fashaikh7/Images/blob/master/SetSessionExportRate.png)

  4. Validate traffic Visualization
[Follow Steps here](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-on-AWS#step-8-validation-of-traffic-via-visualization)

  5. Filtering and capturing relevant data
[Follow Steps here](https://github.com/fashaikh7/Contrail-Security/wiki/Contrail-Security-with-Kubernetes-on-AWS#step-9-filtering-and-capturing-relevant-data)


# 6. Scale, Version control (Rollback) and Upgrade
In this section we'll scale the 3 tier application followed by a rollback. We'll deploy another nginx application and demonstrate upgrade.

  1. Get helm deployment name
  ```
  helm list
  ```

  2. Scale application backend to 3 replicas instead to 1
  ```
  helm upgrade --set scale=3 rousing-guppy ./3-tier-app/
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-scale.png)

  3. Scale application backend to 5 replicas instead of 3
  ```
  helm upgrade --set scale=5 rousing-guppy ./3-tier-app/
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-scale-1.png)

  4. Hit ingress IP and validate via Contrail Security visualization that backend requests are being load balanced

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-redmine-ingress.png)

  a. Contrail Security Visualization for web to app traffic

![](https://github.com/fashaikh7/Images/blob/master/Policy_mapping-5.png)

![](https://github.com/fashaikh7/Images/blob/master/Policy_mapping-7.png)


  5. Roll back to revision '1' with only 1 backend replica
  ```
  helm list // get revision number
  ```

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-4.png)

  ```
  helm rollback rousing-guppy 1
  ```
 ![](https://github.com/fashaikh7/Images/blob/master/Policy_mapping-8.png)

  6. Deploy nginx application
  ```
  helm install ./nginx-with-labels/
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-5.png)

  Hit the ingress and validate nginx is "UP"

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-10.png)

  7. Check existing nginx version
  ```
  kubectl exec -it nginx-79964696b8-lkh8l -- nginx -v   // Get the nginx pod name by "kubectl get pods"
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-6.png)

  8. Upgrade to nginx version from "1.11" to "1.12"
  ```
  helm upgrade --set scale=3,tag="1.12" clunky-mandrill ./nginx-with-labels/
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-7.png)

  9. Check upgraded version
  ```
  kubectl exec -it nginx-7d5f555d75-wqct5 -- nginx -v // Get the nginx pod name by "kubectl get pods"
  ```
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-8.png)  


# 7. Tearing down the setup

  1. Delete all deployments
![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-list-9.png)
  ```
  helm delete clunky-mandrill
  helm delete rousing-guppy
  helm delete errant-alligator
  helm delete opulent-puma
  ```

  2. Delete all Contrail configuration data
  ```
  cd /var/lib/contrail
  rm -rf *
  ``` 
Execute the above on all Contrail nodes


  
 




