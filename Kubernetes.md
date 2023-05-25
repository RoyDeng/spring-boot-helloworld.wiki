# Components

## Pod



## Worker Node

The smallest hardware unit for Kubernetes operation, a Worker Node (Node) corresponds to a machine, which can be a physical machine such as your laptop, or a virtual machine such as an EC2 on AWS or a Computer Engine on GCP.

* kubelet: The administrator of the node is responsible for managing the status of all pods on the node and communicating with the master.
* kube-proxy: The messenger of the Node is responsible for updating the iptables of the Node, so that other objects in Kubernetes that are not in the node can know the latest status of all pods on the node.
* Container Runtime: The Node is really responsible for the program executed by the container. Taking the Docker container as an example, the corresponding container runtime is the Docker engine.

## Master Node

The command center operated by Kubernetes can be simplified as a specialized Node responsible for managing all other Nodes.

* kube-apiserver: Manage the endpoint of the API required by the entire Kubernetes. For example, if you issue the kubectl command from the command line, the command will be sent here. It is responsible for the communication bridge between Nodes. Each node cannot communicate directly with each other and must be referred through the apiserver
Responsible for authentication and authorization of requests in Kubernetes.
* etcd: It is used to store the data of Kubernetes cluster as a backup. When the master fails for some reason, we can restore the state of Kubernetes for us through etcd.
* kube-controller-manager: 
* kube-scheduler: 

![image](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/33a108e7-b662-4c18-9208-ac1674c4fb22)

## Cluster

A collection of multiple nodes and masters in Kubernetes.

## Pod

## Service

## Ingress

![image](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/cb84cd02-a585-4a97-8984-c2bba3e12e5d)

## ConfigMap

## Secret

## Volumes

## Deployment

## StatefulSet

# Architecture

## Worker Processes