# Push Image to a Repository and Deploy the Image with Helm 


podman build -t quay.io/jezhu/distributed-tracing-plugin:0.0.1 .

podman run -it --rm -d -p 9001:80 quay.io/jezhu/distributed-tracing-plugin:0.0.1

podman push quay.io/jezhu/distributed-tracing-plugin:0.0.1


```shell
helm upgrade -i  distributed-tracing-plugin charts/distributed-tracing-plugin -n distributed-tracing-plugin --create-namespace --set plugin.image=quay.io/jezhu/distributed-tracing-plugin:0.0.1
```

# check name and status of current cluster on OCP oc-cli
oc status 

# list all releases in helm on the current cluster 
`$ helm ls --all-namespaces --all`
Name
distributed-tracing-plugin
Namespace 
distributed-tracing-plugin

# $ helm uninstall <releaseName> -n <namespaceOfRelase>
`$ helm uninstall distributed-tracing-plugin -n distributed-tracing-plugin`