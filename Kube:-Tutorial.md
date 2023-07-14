# Learning Kubernetes Basics 

## Scale Your App 
### Purpose <br/>
**"Scaling out a Deployment"** means running multiple instances of the same application. 
The purpose of this is to distribute the workload to multiple Nodes. The Kubernetes Component `Service` is built with a load-balancer to ensure work gets equally distributed between all the Nodes. Scaling schedules Nodes to be allocated and then Pods to be deployed in those Nodes. One of the key features of Kubernetes is automating scaling. Auto-scaling is available through Kubernetes but the tutorial below is how to scale out a deployment manually. 

![https://d33wubrfki0l68.cloudfront.net/8700a7f5f0008913aa6c25a1b26c08461e4947c7/cfc2c/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg](https://d33wubrfki0l68.cloudfront.net/8700a7f5f0008913aa6c25a1b26c08461e4947c7/cfc2c/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg)

### Prerequisite (with minikube)
0. Start `minikube start`
    - optional run web server for dashboard:  `minikube dashboard`

0.1. Create your `Deployment` from an image <br/>
    - `kubectl create deployment kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1`

0.2. Check it's deployed
     -`kubectl get deployments

### Scale out your Deployment 
```
# Create 4 replicas of your deployment 
$ kubectl scale deployments/kubernetes-bootcamp --replicas=4

# Check your deployments 
$ kubectl get deployments 

# Check 4 replica Pods have been created 
$ kubectl get pods -o wide 

# Check the Deployment event log to ensure these replicas were created (there should be 4 Pods with different IP addresses)
$ kubectl describe deployments/kubernetes-bootcamp

```
<img width="970" alt="Screenshot 2023-07-14 at 2 55 43 PM" src="https://github.com/zhuje/openshift-wiki/assets/59589720/bb15281d-95f1-4712-8705-20abf823bae7">




**Source:**
[https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/](https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/)