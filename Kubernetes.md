# Why Is It Needed?

* An orchestration tool to manage Cotainer.
* The prevalence of Microservices requires the effective management of thousands of Containers.
* Orchestration provides:
  * High Availability or no downtime.
  * Scalability or high performance.
  * Disaster recovery (backup and restore).
* Manage container application services across environments (dev, staging, production).

# Four Elements

## Pod

The smallest unit of Kubernetes operation, a pod corresponds to an application, for example, a pod may correspond to an API server. Each pod has an ID, which is the yaml file belonging to the pod. There can be one or more containers in a pod, but in general, it is better to have only one container in a pod. Containers in the same pod share the same resources and network, and communicate with each other through local port numbers.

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

![Master Node & Worker Node](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/33a108e7-b662-4c18-9208-ac1674c4fb22)

## Cluster

A collection of multiple nodes and masters in Kubernetes.

![Pods & Containers & Nodes & Clusters](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/943fd0a2-19c2-47c0-a8e3-a2f2e9b0f439)

## Pod

* The smallest unit of Kubernetes deployment application.
* Abstract container.
* Usually, one pod is configured with one container.
* Each Pod has its own IP.
* When a new pod is rebuilt, the IP will be updated and not fixed.

![Pod](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/77363fdd-8f15-4577-bb16-c8e9db12633e)

## Service

* Its IP is permanently fixed.
* The pod life cycle is not connected to the service, and the restart of the pod does not affect the operation of the service.

![Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/d178313c-b20a-4451-942b-28c9183f4af1)

## Ingress

* Route and https credential domain.
* External service configures domain through ingress.
  * IP is converted to domain.

![Ingress](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/b4349e48-ef4c-4324-98de-03e99a4b5dd7)

## ConfigMap

* It is used to place external configuration files, such as database URLs.

## Secret

* It is used to store confidential information, such as database users and passwords.
* It is encoded in Base64.

![Secret](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/70aaeb07-4533-4e1d-b8b8-de42297942a0)

## Volumes



## Deployment



## StatefulSet

* For containers that need to record Stateful, such as Elasticsearch, mongoDB, MySQL.

![StatefulSet](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/cc205b5b-a302-4bd0-a2b7-49139dca07a6)

# Architecture

## Worker Processes

Each node must have 3 processes installed.

* Kubelet
  * The communication medium between node and container.
* Kube Proxy
  * Forward the request.
  * Communicate across nodes through services.
* Container Runtime

## Master Processes

Each node must have 4 processes installed.

* Api Server
  * To manage the entire Cluster, you can query pods through cmd commands.
* Scheduler
  * Knowing the node resource usage determines which node is allocated to create a pod.
* Controller Manager
  * Detect cluster state changes.
  * When the pod dies, perform the recovery steps.
    * Controller manager -> Scheduler -> Kubelet
* ETCD
  * Store master data (key-value).
  * Application data is not stored.

![Architecture](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/32c09518-ae66-4528-9343-b70628b63dab)

## Worker/Master Setup

## Communication Between Core Components

![Communication](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/ba22ca56-23a8-4dcd-b4bd-2c82e3c07eba)

# Setup



# Yaml Configuration File

## Namespace

* Organize resources in namespaces.
* Virtual cluster inside a cluster.

### Four default namespaces

* kube-system
  * The process of the system.
  * manager master/kubectl process.
* kube-public
  * Public accessible data.
  * configMap (contains cluster information).
* kube-node-lease
  * It determines the availability of the node.
* default
  * The pod created by the user does not specify the default location of the namespace.

### Why Use Namespace

1. All pods are in the same namespace, which is difficult to manage.

2. Multiple teams use Kubernetes for development, and the same name will directly override the pod.

3. Resource sharing: Staging and development.

4. Access and resource limits on namespaces.

### Features

* Each Namespace needs to define its own ConfigMap and Secret.
* Access service in another namespace.
* Component cannot be created in namespace.

### Management Tools (Kubens)

* [Installation](https://github.com/ahmetb/kubectx#installation)
* Query namespace.
  ```bash
  kubens
  ```
* Switch namespaces.
  ```bash
  kubens my-namespace
  ```