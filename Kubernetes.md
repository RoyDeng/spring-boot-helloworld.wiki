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

# Kubernetes Components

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

Provides components for Pod-mounted storage systems. This storage system can be remote or on the cloud or on a local machine. It should be noted that k8s only maintains the state, and does not maintain the state of the storage system mounted by the Pod.

![Volumes](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/0c3cbb50-8a63-4eae-83cd-5ad0d0d37293)

## Deployment

* Configure pods via blueprints.
* Abstract pods.
* When the pod crashes, the replica can be used for backup. However, the db container cannot be backed up through the deployment replica, but needs to go through the Statefulset.
* Stateless.

![Deployment](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/c64b9511-37c5-408a-b55d-e6c78b05cd1f)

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

* Worker need more resource.
* Master need less resource.
* Add new Master/Work Node:
  * Get new bare server.
  * Install all the master/worker node processes.
  * Add it to the cluster.

## Communication Between Core Components

![Communication](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/ba22ca56-23a8-4dcd-b4bd-2c82e3c07eba)

# Setup

## Common kubectl Commands

### Get Kubernetes Status

```bash
kubectl get nodes | pod | services | replicaset| deployment [name]
```

### Debug

#### Search Pod Execution Records

```bash
kubectl logs [pod name]
```

#### Search Pod Status

```bash
kubectl describe pod [pod name]
```

#### Directly Open the Container Terminal Inside the Pod

```bash
kubectl exec -it [pod name] --bin/bash
```

#### Execute kubectl With Configuration File

```bash
kubectl apply -f [file name]
```

# Yaml Configuration File

## metadata

This section is about the markup content of this published component.

```yml
metadata:
  name: nginx-deployment
  labels:
    app: nginx
```

## specification

This part is used to specify how to run the component, which can also be said to be the target state. It should be noted that the properties of spec will vary with the kind.

```yml
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16
        ports:
        - containerPort: 80
```

## template

There is a special attribute template in the spec. It can be found that the template has its own metadata and spec. The template here is a `blueprint` of a Pod.

```yml
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16
        ports:
        - containerPort: 80
```

## label and selector

In Kubernetes configuration files, label is used to mark components. These marks can be used to identify different components and establish `connections`.

In the Kubernetes configuration file, selector can be used to select the components to be paired according to the label.

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.16
        ports:
        - containerPort: 8080
```

```yml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

nginx-service corresponds to the pod whose metadata is app: nginx through the selector.

# Namespace

* Organize resources in namespaces.
* Virtual cluster inside a cluster.

![Namespace](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/bd02b33d-66b9-4333-a4ed-bc43433bfd99)

## Four default namespaces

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

## Why Use Namespace

1. All pods are in the same namespace, which is difficult to manage.

  ![Resource Classification](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/9c158e77-2faa-45d8-81c9-3a684600ab12)

2. Multiple teams use Kubernetes for development, and the same name will directly override the pod.

  ![Avoid Deployment Conflicts](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/8d025b1d-f4d1-4dd9-9467-469df876dded)

3. Resource sharing: Staging and development.

  ![Resource Sharing](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/6efc6bdf-2fa0-453d-93f6-4df6d5088624)

4. Access and resource limits on namespaces.

  ![Limit Resource and Access](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/63e1d062-8945-4568-818e-933e38cbe44e)

## Features

* Each Namespace needs to define its own ConfigMap and Secret.
* Access service in another namespace.

  ![Namespace Feature1](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/0b8782d1-89e5-49ff-adf0-31ba7e13fe3c)

* Component cannot be created in namespace.

  ![Namespace Feature2](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/89ef80af-57aa-4481-881e-88c1891fc3db)

## Management Tools (Kubens)

* [Installation](https://github.com/ahmetb/kubectx#installation)
* Search namespaces.
  ```bash
  kubens
  ```
* Switch namespaces.
  ```bash
  kubens my-namespace
  ```

# Ingress

We have deployed a pod, and when we want to access it through a browser, one way is to create an external service, so that we can access it through the external IP of the service and the port of the open service, but This approach is actually very inconvenient, because it is necessary to find the external IP of the service.

![External Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/bdc79824-be1f-43d5-89fb-134527a77d0b)

```yml
apiVersion: v1
kind: Service
metadata:
  name: myapp-external-service
spec:
 selector:
   app: myapp
 type: LoadBalancer
 ports:
   - protocol: TCP
     port: 8080
     targetPort: 8080
     nodePort: 35010
```

At this time, the ingress component will be needed to provide domain name service, allowing users to access it through the domain name.

![Ingress](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/42a8d163-2abc-46f3-9468-43cfaba4f91c)

```yml
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - backend:
         serviceName: myapp-internal-service
         servicePort: 8080
```

Internal Service

```yml
apiVersion: v1
kind: Service
metadata:
  name: myapp-internal-service
spec:
  selector:
    app: myapp
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 8080
```

## Ingress Controller

The Ingress controller is responsible for fulfilling the Ingress, usually with a load balancer, though it may also configure our edge router or additional frontends to help handle the traffic:

* Evaluates and processes Ingress rules.
* Manage redirections.
* Entrypoint to the cluster.

![Ingress Controller](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/691e7677-a24f-47bc-aa15-eb4eba2240ff)

If we use a Cloud provider's load balancer, we don't have to implement it by ourselves.

## Multiple Paths for Same Hosts

### One Domain Many Service

```yml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: simple-fanout-example
  annotations:
    nginx.ingress.kubernetes.io/rewrite-targer: /
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /analytics
        backend:
          serviceName: analytics-service
          servicePort: 3000
      - path: /shopping
        backend:
          serviceName: shopping-service
          servicePort: 8080
```

![One Domain Many Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/d005aef8-adef-4e76-97a6-1919aef24dfa)

### Sub-Domains

```yml
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: name-virtual-host-ingress
spec:
  rules:
  - host: analytics.myapp.com
    http:
      paths:
        backend:
          serviceName: analytics-service
          servicePort: 3000
  - host: shopping.myapp.com
    http:
      paths:
        backend:
          serviceName: shopping-service
          servicePort: 8080
```

![Sub-Domains](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/36f3c10e-11df-46ef-a8ab-7209b802b8bf)

## TLS

```yml
apiVersion: v1
kind: Secret
metadata:
  name: testsecret-tls
  namespace: default
data:
  tls.crt: base64 encoded cert
  tls.key: base64 encoded key
type: kubernetes.io/tls
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-example-ingress
spec:
  tls:
  - hosts:
      - https-example.foo.com
    secretName: testsecret-tls
  rules:
  - host: https-example.foo.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: service1
            port:
              number: 80
```

# Helm

Package manager for Kubernetes.

## Chart

![Helm Chart](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/7bd006e2-ff90-47c4-ba6e-111bee0be722)

### Structure

* Chart.yaml: Record some metadata about Chart, such as apiVersion, kubeversion.
* values.yaml: Some parameter values ​​of some .Value objects by default.
* charts: All chart yaml files that depend on this Chart.
* templates: Save the template files used by this Chart, these template files can access the settings in values.yaml.
* crds: Save a customizable resource definition file.

### Sharing Helm Charts

Search package command:

```bash
helm search <keyword>
```

## Usage Scenarios

### Templating Engine

Assuming that the build content of multiple container services we want to publish is only different in name and version, we can write a build template in the same place, and then use variables to import it in different places.

container-pod-template.yaml

```yml
apiVersion: v1
kind: Pod
metadata:
  name: {{ .Values.name }}
spec:
  containers:
  - name: {{ .Values.container.name }}
    image: {{ .Values.container.image }}
    port: {{ .Values.container.port }}
```

values.yaml

```yml
name: my-app
container:
  name: my-app-container
  image: my-app-image
  port: 9001
```

### Values Injection Into Template Files

1. Assign the values ​​parameter to another setting in my-values.yaml.

  ```bash
  helm install --values=my-values.yaml <chartname>
  ```

2. Add --set to specify the parameter value.

  ```bash
  helm install --set version=2.0.0
  ```

### Publish the Same Application in Different Environments

Just package the original application into a Chart, and then publish it on Kubernetes clusters in different environments.

### Release Management

After Helm is released, it will record the version of each release.

* Add new Chart.

  ```bash
  helm install <chartname>
  ```

* Update Chart.

  ```bash
  helm update <chartname>
  ```

* Rollback Chart

  ```bash
  helm rollback <chartname>
  ```

# Volume

## Storage Requirements

* It cannot depend on pod lifecycle.
* All nodes are accessible.
* When the cluster crashes, the storage must not be affected.

```yml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv001
spec:
  capacity:
    storage: 2Gi
  accessModes:
  - ReadWriteOnce
  hostPath:
    path: /tmp
```

## PersistentVolumeClaim Component

* Decoupling: Decoupling Volume from specific storage locations provides flexibility and portability
* Separation of responsibilities: Volume and PVC are defined by the developer, just put forward the storage requirements, let the K8s administrator do the persistent storage of the bound entity, PVC only regulates the access requirements, such as the storage size.

![PersistentVolume vs PersistentVolumeClaim](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/c5fa7a5a-966f-4d90-8041-542825d5df75)

```
apiVersion: v1
kind: Pod
metadata:
  name: pvc-nginx
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
    - containerPort: 80
    volumeMounts: 
      - name: volume-pv
        mountPath: /usr/share/nginx/html
  volumes:
  - name: volume-pv
    persistentVolumeClaim:
      claimName: pv-claim

---
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: pv-claim
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

## Storage Class

* Storage Backend is defined in the StorageClass component via `provisioner` attribute.
* Each storage backend has own provisioner.
* Provisioner is a field that determines which volume plugin should be used to provision the PVs. There are many volume plugins that are classified as either internal or external provisioners.

| Volume Plugins       | Provisioner              |
|----------------------|--------------------------|
| GCEPersistentDisk    | kubernetes.io/gce-pd     |
| AWSElasticBlockStore | kubernetes.io/aws-ebs    |
| AzureFile            | kubernetes.io/azure-disk |
| AzureDisk            | kubernetes.io/azure-disk |

```yml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard-us-centrall-a-b-c
provisioner: kubernetes.io/gce-pd
parameters:
  type: pd-standard
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer 
allowedTopologies:
- matchLabelExpressions:
  - key: failure-domain.beta.kubernetes.io/zone
    values:
    - us-central1-a
    - us-central1-b
    - us-central1-c
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nginx-pvc
  namespace: default
  labels:
    app: nginx
    role: backend
spec:
  accessModes:
    - ReadOnlyMany
  resources:
    requests:
      storage: 8Gi
  storageClassName: standard-us-centrall-a-b-c
```

![Storage Class](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/cf4e0ad8-acdc-4fc3-8b76-03cac065abe3)

# StatefulSet

## Stateless

A stateless app is an application program that does not save client data generated in one session for use in the next session with that client.

## Stateful

A stateful app is a program that saves client data from the activities of one session for use in the next session.

![Stateless vs Stateful](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/9a9eb082-3f6f-478c-82ff-dd1dab5c85d3)

# Service

## Why Need Service

* Each pod has its own IP, and restarting the pod will change the IP.
* Advantages of service:
  * There is a fixed IP.
  * Load balance.
  * Low coupling, separate deployment and service.
  * Combine the inner cluster with the outer cluster.

## ClusterIP Service

* Service Endpoints

  ```bash
  kubectl get endpoints
  ```

  * Kubernetes creates an endpoint object:
    * The name is the same as Service.
    * Search service members and endpoints.

```yml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

![ClusterIP Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/fdd0d488-80f5-42a5-b9bf-efeb99b29981)

### Clusterip Service With Multiple Ports

![Multiple Ports](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/99ce5be1-e2c0-4318-b0f7-02ff21205078)

## Headless Service

* Service for StatefulSet.

![Headless Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/73c001dd-6a5e-4f52-87c3-74acee02e763)

## Nodeport Service

* It provides an external port to connect pods not inside the cluster.
* The port range is 30000-32767.
* It is not suitable for production environment.

  ```bash
  kubectl get svc
  ```

  ![Nodeport Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/2c08f7ba-fe8a-4390-9882-c1bec1654216)

```yml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
      nodePort: 30007
```

![Nodeport Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/98172408-d4df-4988-86a1-98d7f116428e)

## LoadBalancer Service

* The Cloud provides the LoadBalancer service, but the local physical machine does not.
* LoadBalancer service is an extension of NodePort service.
* NodePort service is an extension of ClusterIP service.

  ![Extension](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/e46750ff-7713-40ba-9bef-c2fb8d5bf8a6)

* The Production environment can replace Nodeport service with Ingress or loadbalancer.

```yml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

![LoadBalancer Service](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/4d854468-617d-4172-abb0-e39172e19fe6)

# Health Check

Confirm that the pod service is alive.

## Methods

* ExecAction: Executes a command inside the pod. Assumed successful when the command returns 0 as exit code.
* TCPSocketAction: Checks for a state of a particular port on the pod. Considered successful when the state of the port is open.
* HTTPGetAction: Performs a GET request on pod’s IP. Assumed successful when the status code is greater than 200 and less than 400

## Probe

* Startup Probe: Startup Probe checks the pod to start running.
* Liveness Probe: Liveness probe checks the status of the pod.
* Readiness Probe: Readiness probe checks whether your application is ready to serve the requests.

### Liveness Probe

It checks the status of the pod.

```yml
apiVersion: apps/v1beta1
kind: Deployment
metadata:
  name: front-end
  namespace: instavote
  labels:
    app: front-end
    env: dev
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: front-end
        env: dev
    spec:
      containers:
        - name: front-end
          image: schoolofdevops/frontend
          imagePullPolicy: Always
          ports:
            - containerPort: 8079
          livenessProbe:
            tcpSocket:
              port: 8079
            initialDelaySeconds: 5
            periodSeconds: 5
```

### Readiness Probe

It checks whether your application is ready to serve the requests.

```yml
apiVersion: apps/v1beta1
kind: Deployment
metadata:
  name: front-end
  namespace: instavote
  labels:
    app: front-end
    env: dev
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: front-end
        env: dev
    spec:
      containers:
        - name: front-end
          image: schoolofdevops/frontend
          imagePullPolicy: Always
          ports:
            - containerPort: 8079
          readinessProbe:
            httpGet:
              path: /
              port: 8079
            initialDelaySeconds: 5
            periodSeconds: 3
```