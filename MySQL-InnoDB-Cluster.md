# Introduction

MySQL InnoDB Cluster provides a complete high availability solution for MySQL. MySQL Shell includes an AdminAPI that allows you to easily configure and manage groups of at least three MySQL server instances to operate as InnoDB clusters. Each MySQL server instance runs MySQL Group Replication. This Group Replication provides a mechanism to replicate data within an InnoDB cluster with built-in failover capabilities.

MySQL Router automatically configures itself according to the cluster you deploy and transparently connects client applications to server instances. If a server instance fails unexpectedly, the cluster is automatically reconfigured. In the default single-primary mode, an InnoDB cluster has a single read-write server instance (primary node). Multiple secondary server instances are replicas of the primary server. If the primary goes down, the secondary is automatically promoted to the primary's role. MySQL Router detects this and forwards the client application to the new primary server. Advanced users can also configure a cluster to have multiple primaries.

![Architecture](https://user-images.githubusercontent.com/29953421/232991257-083a1039-215a-46ed-8845-ad6c78af88b5.png)

1. There are three service nodes in MySQL Servers (the number of service nodes specified on the official website is at least `3` and at most `9`), if there are too many, it may cause performance degradation.

   1. There is one master node and two slave nodes.
   2. The master node can perform read and write operations, and the slave node can only perform read operations.
   3. The cluster setting defaults to single-master mode, and of course it can also be set to multi-master mode.

2. The MySQL Router node mainly performs request routing, and routes the requests sent by the client to different MySQL server nodes.
3. MySQL Shell (Cluster Admin) MYSQL client, used to manage and configure clusters.
4. Client App (MYSQL Connector), this node deploys the project.

# Deployment Using Kubernetes

![Deployment using K8S](https://user-images.githubusercontent.com/29953421/233018643-d0bf6589-6408-42b2-ab02-0a4cc2b904e3.png)