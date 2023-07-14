# Learning Kubernetes Basics 

## Scale Your App 
### Purpose <br/>
**"Scaling out a Deployment"** means running multiple instances of the same application. 
The purpose of this is to distribute the workload to multiple Nodes. The Kubernetes Component `Service` is built with a load-balancer to ensure work gets equally distributed between all the Nodes. Scaling schedules Nodes to be allocated and then Pods to be deployed in those Nodes. One of the key features of Kubernetes is automating scaling. Auto-scaling is available through Kubernetes but the tutorial below is how to scale out a deployment manually. 

![https://d33wubrfki0l68.cloudfront.net/8700a7f5f0008913aa6c25a1b26c08461e4947c7/cfc2c/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg](https://d33wubrfki0l68.cloudfront.net/8700a7f5f0008913aa6c25a1b26c08461e4947c7/cfc2c/docs/tutorials/kubernetes-basics/public/images/module_02_first_app.svg)

### Prerequisite (with minikube)
```
# start minikube 
$ minikube start

# optional run web server for dashboard 
$ minikube dashboard

# create your `Deployment` from an image 
$ kubectl create deployment kubernetes-bootcamp --image=gcr.io/google-samples/kubernetes-bootcamp:v1

# Check it's deployed
$ kubectl get deployments

# create a service at port :8080 on this deployment 
$ kubectl expose deployment/kubernetes-bootcamp --type="NodePort" --port 8080

# check the service is created 
$ kubect get service 
```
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

# scale down 
$ kubectl scale deployments/kubernetes-bootcamp --replicas=2
```
<img width="970" alt="Screenshot 2023-07-14 at 2 55 43 PM" src="https://github.com/zhuje/openshift-wiki/assets/59589720/b5ce85e4-1705-4293-8717-8ed78b4f2e83">



### Check LoadBalancing 
```
# describe the service to get more information on the exact endpoints for the replicas 
$ kubectl describe services/kubernetes-bootcamp


# create an environmental variable to
$ export NODE_PORT="$(kubectl get services/kubernetes-bootcamp -o go-template='{{(index .spec.ports 0).nodePort}}')" 

# curl 
$ curl http://"$(minikube ip):$NODE_PORT"
```
<img width="643" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/4c7ef814-1a5d-4cc5-816f-3ab259f9a74a">


**Source:**
[https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/](https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/)