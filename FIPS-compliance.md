### Offical Docs 
https://docs.google.com/document/d/1CTpSwITQfOgoOTlPITZNJZy0ltYz60hxkmWsLemCqw0/edit#heading=h.9fkl85d6p0c5

### Objective 
FIPS compliance is a government standard (Advance Encryption Standard) that must be met any library that is imported in our application. Common libraries that do NOT meet this standard is:
- `x/cyrpto` for golang
- `bcyrpt1` in javascript 

### openshift/release -- configuration held for openshift repo CI 
We need to add a reference `fips-check-image-scan` for our repositories to be scanned for fips compliance when the CI is run. 
See example below. 
![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/4430464e-347a-4fc4-97f8-c14b2bc6f17e/a007eaee-9c8f-48ef-8703-cd7e8a12beea/image.png)
https://github.com/openshift/release/blob/master/ci-operator/config/openshift/cert-manager-operator/openshift-cert-manager-operator-master.yaml

### How it works 
- Node, Operator, Images must all work with the same version of operating system (currently RHEL 9 is the standard, as of August 26 2024). 
