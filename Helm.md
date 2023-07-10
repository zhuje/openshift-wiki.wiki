# Push Image to a Repository and Deploy the Image with Helm 
1. Build and push an image to quay.io (RedHat's image repository) 

```
$ cd distributed-tracing-repository
$ podman build -t quay.io/jezhu/distributed-tracing-plugin:0.0.1 .
$ podman run -it --rm -d -p 9001:80 quay.io/jezhu/distributed-tracing-plugin:0.0.1
$ podman push quay.io/jezhu/distributed-tracing-plugin:0.0.1
```

2. Deploy image using Helm 
This will add your the distributed tracing plugin on top of the OpenShift-console.
```shell
$ helm upgrade -i  distributed-tracing-plugin charts/distributed-tracing-plugin -n distributed-tracing-plugin --create-namespace --set plugin.image=quay.io/jezhu/distributed-tracing-plugin:0.0.1
```

```
# check name and status of current cluster on OCP oc-cli
$ oc status 
```

```
function test() {
  console.log("This code will have a copy button to the right of it");
}
```


# list all releases in helm on the current cluster 
`$ helm ls --all-namespaces --all`
Name
distributed-tracing-plugin
Namespace 
distributed-tracing-plugin

# $ helm uninstall <releaseName> -n <namespaceOfRelase>
`$ helm uninstall distributed-tracing-plugin -n distributed-tracing-plugin`