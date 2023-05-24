# Components

## Worker Node

The smallest hardware unit for Kubernetes operation, a Worker Node (Node) corresponds to a machine, which can be a physical machine such as your laptop, or a virtual machine such as an EC2 on AWS or a Computer Engine on GCP.

* kubelet: The administrator of the Node is responsible for managing the status of all Pods on the Node and communicating with the Master.
* kube-proxy: The messenger of the Node is responsible for updating the iptables of the Node, so that other objects in Kubernetes that are not in the Node can know the latest status of all Pods on the Node.
* Container Runtime: The Node is really responsible for the program executed by the container. Taking the Docker container as an example, the corresponding Container Runtime is the Docker Engine.

## Master Node

The command center operated by Kubernetes can be simplified as a specialized Node responsible for managing all other Nodes.

* kube-apiserver
* 

![image](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/33a108e7-b662-4c18-9208-ac1674c4fb22)

