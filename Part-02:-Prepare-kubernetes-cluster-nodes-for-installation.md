# Configure kubernetes cluster machines
## Kubernetes Nodes
There are two categories of nodes in a Kubernetes cluster, namely:
* **Master Node:** This handles the control API calls for the pods, replications controllers, services, nodes and other components of a Kubernetes cluster.
* **Worker Node:** Provides the run-time environments for the containers. A set of container pods can span multiple nodes.
In your Master / Worker nodes. 

The following are minimum hardware requirements recommendation.

* **Memory:** 2 GiB or more of RAM per machine
* **CPUs:** At least 2 CPUs on the control plane machine.
* Internet connectivity for pulling containers required (Private registry can also be used)
* Full network connectivity between machines in the cluster - This is private or public

## Labs Setup
The Labs used in this guide has three servers - One Master Node and two Worker nodes where containerized workloads will run. Additional nodes can be added to suit your desired environment load requirements. For HA, three control plane nodes are required with control plane API endpoint.

Nodes will be used in my lab setup was as follows.

| Server Role | Host Name | Configuration | IP Address |
| :--- | :----: | :---: | :---: |
| Master | master | 4GB Ram, 2vcpus | 192.168.0.116 |
| Worker | node1 | 4GB Ram, 2vcpus | 192.168.0.117 |
| Worker | node1 | 4GB Ram, 2vcpus | 192.168.0.118 |
