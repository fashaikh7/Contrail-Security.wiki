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
![Example of ntp.conf](https://github.com/fashaikh7/Contrail-Security/blob/master/ntp.conf)


# Demo Topology

![](https://github.com/fashaikh7/Images/blob/master/CS-Helm-Topology.png)


# Intent
To deploy Contrail via HELM on top of Kubernetes and then bring up a real world application (3 tier-app) and show case Contrail Security. We'll do the following:

1. Install Kubernetes
2. Install Helm 
3. Deploy Contrail-CNI via Helm
4. Deploy Contrail-Web-UI via Helm
5. Deploy 3 tier Application via Helm
6. Validate 3-tier application
6. Contrail visualization 



# 1. Install Kubernetes






