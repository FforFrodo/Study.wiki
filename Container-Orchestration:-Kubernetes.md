## *K8s Cluster Structure:*
- A Kubernetes cluster consists of a set of worker machines, called nodes, that run containerised applications. Every cluster has at least one worker node.  
![](https://d33wubrfki0l68.cloudfront.net/2475489eaf20163ec0f54ddc1d92aa8d4c87c96b/e7c81/images/docs/components-of-kubernetes.svg)

1. **The worker node(s):**  
 - host the Pods that are the components of the application workload.  
2. **The control plane manages:** 
 - the worker nodes and the Pods in the cluster.  

**In Production environments**;  
the control plane usually runs across multiple computers and a cluster usually runs multiple nodes,   
providing fault-tolerance and high availability.

## *Control plane components* _(Master node)_
- The control planes components make global decisions about the cluster 
e.g. scheduling,  
- as well as detecting and responding to cluster events 
e.g. starting up a new pod when a deployment's replicas field is unsatisfied

### *kube-apiserver*
### *etcd*
### *kube-scheduler*
### *kube-controller-manager*
### *cloud-controller-manager*

## *Node Components*
Node components run on every node, mainting running pods and providing the Kubernetes runtime environment.

### *kublet*
- Kubelt is an agent that runs on each node in the cluster.  
- It makes sure containers are running in a pod.
- The Kubelet takes a set of PodSpecs which are provided through various mechanisms,  
and ensures that the containers described in those PodSpecs are running and healthy.  
- The kubelet does not manage containers which are not created by Kubernetes.  

### *kube-proxy*
- kube-proxy is a network proxy that runs on each node in the cluster, implementing part of the Kubernetes Service concept.  
- kube-proxy maintains network rules on nodes. These network rules allow network communication to you Pods from network sessions inside or outside of your cluster.
- kube-proxy uses the operating system packet filtering layer if there is one and it's available. Otherwise the kube-proxy forwards the traffic itself

### *Container runtime*
- The container runtime is the software responsible for running containers.
- Kubernetes supports container runtimes such as containerd, CRI-O,  
and any other implementation of the Kubernetes CRI (Container Runtime Interface)


## **Addons**
### *DNS*
- All clusters should have cluster DNS. It is a server in addition to others in the environment, which serves DNS records for Kubernetes services.  
- Containers started by Kubernetes automatically include this DNS server in their DNS searches.  

### *Web UI*
- The Dashboard is a general purpose web based UI for Kubernetes clusters.  
- It allows users to manage and troubleshoot applications running in the cluster, as well as the cluster itself.

### *Container Resource Monitoring*
- Container Resource Monitoring records generic time-series metrics about containers in a central database, and provides a UI for browsing that data.

### *Cluster Level Logging*
- A cluster level logging mechanism is responsible for saving container logs to a central log store with search/browsing interface.

### **Helm**
### **Kubectl**

## *Cloud Platforms*
### *Google Cloud Platform*
### *Amazon Web Services*
### *Azure*
### *Openshift*


https://kubernetes.io/docs/concepts/overview/components/