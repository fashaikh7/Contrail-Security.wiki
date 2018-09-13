#
This page covers some demo tricks that you could follow.

## Setting analytic data and statistics to 2 hours instead of defaults
Some demo or POC setups do not have enough host memory and hence at times collector would stop writing to Cassandra if a certain threshold is hit. In order to avoid such a scenario, you could follow the below steps:

1. Log on to your analytic container
    - docker exec -it analytics_collector_1 bash
2. Edit the following parameters in your entrypoint.sh to either 2 or 10 hours. Save and exit from the container
    - [DEFAULT]
    - analytics_data_ttl=${ANALYTICS_DATA_TTL:-2}
    - analytics_statistics_ttl=${ANALYTICS_STATISTICS_TTL:-2}
3. Restart analytics_collector_1 container
    - docker stop analytics_collector_1
    - docker start analytics_collector_1
4. Validate that correct parameter is set in contrail-analytic-api.conf
    - docker exec -it analytics_collector_1 bash
    - vi /etc/contrail/contrail-collector.conf

### Cleanup /var
For setups already in bad state and require you to cleanup /var, the following steps could be followed to recover
1. Follow steps #1 above
2. Stop collector container
    - docker stop analytics_collector_1
3. Log on to analyticsdatabase_cassandra_1 container
    - docker exec -it analyticsdatabase_cassandra_1 bash
4. Remove all data in "ContrailAnalyticsCql" and exit
    - cd /var/lib/cassandra/data/ContrailAnalyticsCql
    - rm -rf *
5. Start collector container
    - docker start analytics_collector_1
6. Restart analyticsdatabase_cassandra_1
    - docker restart analyticsdatabase_cassandra_1
7. Check disk space
    - df -h | grep /dev/mapper/

Note: To disable writes to DB:
![](https://github.com/fashaikh7/Images/blob/master/Disable-commits-to-cassandra.png)


## Setting up K8s dashboard.
1. kubectl create -f [kubernetes-dashboard.yaml](https://raw.githubusercontent.com/fashaikh7/Contrail-Security/master/kubernetes-dashboard.yaml)
2. Validate dashboard is "UP"
    
kubectl get service -n kube-system

![](https://github.com/fashaikh7/Images/blob/master/K8-get-K8dashboard.png)

3. Copy the token
   
kubectl describe secret contrail-kube-manager -n kube-system

![](https://github.com/fashaikh7/Images/blob/master/Copy-token.png)

Note: If you brought up K8s via ansible-deployer then you'll find the token by the following steps below:

'''   
a. kubectl describe secret contrail-kubemanager -n contrail

'''

4. To access the dashboard, you can assign a FIP to the service IP or enable SNAT/IP-Fabric feature.

https://<service_ip>:443

5. Access the dashboard via "Token"

![](https://github.com/fashaikh7/Images/blob/master/dasboard-signin.png)

6. K8 dashboard

![](https://github.com/fashaikh7/Images/blob/master/K8-dasboard.png)


   





