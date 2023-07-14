# Learning Kubernetes Basics 

## Scale Your App 
### Purpose <br/>
**"Scaling out a Deployment"** means running multiple instances of the same application. 
The purpose of this is to distribute the workload to multiple Nodes. The Kubernetes Component `Service` is built with a load-balancer to ensure work gets equally distributed between all the Nodes. Scaling schedules Nodes to be allocated and then Pods to be deployed in those Nodes. One of the key features of Kubernetes is automating scaling. Auto-scaling is available through Kubernetes but the tutorial below is how to scale out a deployment manually. 

![https://d33wubrfki0l68.cloudfront.net/8700a7f5f0008913aa6c25a1b26c08461e4947c7/cfc2c/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg](https://d33wubrfki0l68.cloudfront.net/8700a7f5f0008913aa6c25a1b26c08461e4947c7/cfc2c/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg)

**Source:**
[https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/](https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/)