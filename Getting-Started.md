# Onboarding 
### Setting Up Your Accounts 
https://source.redhat.com/groups/public/openshift/openshift_wiki/setting_up_your_accounts_openshift
### OpenShift Observability Onboarding Guide 
What to do in your first two months. <br/>
[https://docs.google.com/document/d/19PaKuf-jDJ3mwkYK946xiA2jxsFEX3L296JIJQIBDgE/edit](https://docs.google.com/document/d/19PaKuf-jDJ3mwkYK946xiA2jxsFEX3L296JIJQIBDgE/edit) 

# OpenShift Tutorials 
### Home for OpenShift and Kubernetes Learning 
[https://developers.redhat.com/learn/openshift](https://developers.redhat.com/learn/openshift)
### Foundations of OpenShift 
[https://developers.redhat.com/learn/openshift/foundations-openshift](https://developers.redhat.com/learn/openshift/foundations-openshift)
### Container Fundamentals 
[https://developers.redhat.com/learn/openshift/container-fundamentals](https://developers.redhat.com/learn/openshift/container-fundamentals)
### Using OpenShift
[https://developers.redhat.com/learn/openshift/using-openshift](https://developers.redhat.com/learn/openshift/using-openshift)
### Using OpenShift Pipelines 
[https://developers.redhat.com/developer-sandbox/activities/using-openshift-pipelines](https://developers.redhat.com/developer-sandbox/activities/using-openshift-pipelines)

# Tools Access 
### The Source 
Red Hat's Intranet 
[https://sour[ce.redhat.com/](https://source.redhat.com/)
### ServiceNow 
Red Hat's Service Request Portal 
[https://redhat.service-now.com/help?id=rh_landing](https://redhat.service-now.com/help?id=rh_landing)
### Errata Tool Access 
##### Prerequisite: 
You need to turn on your VPN. When asked to log in use your Red Hat username and <b>Kerberos<b/> password (not your pin + authentication code).
#### Instructions: 
Request for both the Stage and Production Errata Tool Access. In the form answer `For service account: no`, `Select Role: Devel`. Service accounts are for automated services, and the role `Devel` is the developer role. 
#### Links: 
Request Forms : [https://redhat.service-now.com/help?id=rh_search&q=errata tool&ct=sc](https://redhat.service-now.com/help?id=rh_search&q=errata%20tool&ct=sc)
<br/>
Errata Tool Documentation: [https://errata.devel.redhat.com/documentation/user-guide/intro-introduction.html#roles](https://errata.devel.redhat.com/documentation/user-guide/intro-introduction.html#roles)



# Tutorials 
### Some Things to Keep in Mind 
70% is doing, 20% is discussion, 10% is reading <br/>

Goals: 
- understand standard industry practices
- defines a mental model of how these technologies interact 

Order of Learning: <br/>
- Docker (building containers) 
- Kubernetes (container orchestration) 
- Operator SDK (automating and self-healing applications) 

### Kubernetes 
- [Kubernetes Tutorial for Beginners from TechWorld with Nana](https://www.youtube.com/watch?v=X48VuDVv0do)
- [https://kubebyexample.com/](https://kubebyexample.com/)

### Operators 
- [Tutorial: Introduction to Kubernetes Operators and the Operator Framework from Linux Foundation](https://www.youtube.com/watch?v=pTbuHoMp68s)

### OpenShift Developer's Interactive Tutorials and Sandbox 
- [https://developers.redhat.com/learn/openshift](https://developers.redhat.com/learn/openshift)
- [https://developers.redhat.com/developer-sandbox/activities](https://developers.redhat.com/developer-sandbox/activities)

### RedHat Products and Technology (PnT) BootCamp 
- [https://source.redhat.com/groups/public/pnt_intern_program/bootcamp_recordings_and_slides](https://source.redhat.com/groups/public/pnt_intern_program/bootcamp_recordings_and_slides)

### React 
- React 101: [https://www.codecademy.com/learn/react-101](https://www.codecademy.com/learn/react-101)
- React Advanced: [https://www.codecademy.com/learn/learn-advanced-react](https://www.codecademy.com/learn/learn-advanced-react)<br/> 

# E-Books 
### Red Hat Free Ebooks 
[https://developers.redhat.com/e-books](https://developers.redhat.com/e-books)

- OpenShift for Developers 
- Reliability Nightmares 
- Kubernetes Operators 
- Kubernetes Patterns 

### Google's SRE (site reliability engineer -- describes use cases for observability) 
[https://sre.google/books/](https://sre.google/books/)

### Learning Arcade 
[https://arcade.redhat.com/](https://arcade.redhat.com/)
[https://www.codingame.com/start/](https://www.codingame.com/start/)

# Repositories 
### OpenShift Observability UI Plugins 
Dynamic Plugin | Associated Operator   | git repo(Link) | wiki 
-- | -- | -- | -- 
Logging | [Loki](https://github.com/openshift/loki) | https://github.com/openshift/logging-view-plugin 
Monitoring | [Cluster Monitoring Operator (Thanos\Prometheus)](https://github.com/openshift/cluster-monitoring-operator) |   https://github.com/openshift/monitoring-plugin 
Tracing* | [Jaeger](https://github.com/jaegertracing/jaeger-operator) |  https://github.com/zhuje/tracing-console-plugin 
Dashboard | No Operator -- this allows custom dashboards | https://github.com/openshift/console-dashboards-plugin | [dashboard-console-plugin](https://github.com/zhuje/openshift-wiki/wiki/Plugins#dashboard-console-plugin)
*plugin is still in progress 

### OpenShift Console 
[https://github.com/openshift/console](https://github.com/openshift/console)

### korrel8r
[https://github.com/korrel8r/korrel8r#quick-start](https://github.com/korrel8r/korrel8r#quick-start)


# Topics to know for OpenShift Observability UI 
- Monitoring 
    - Prometheus, Thanos 
- Logging 
     - Loki 
- Tracing 
    - Jaeger 
- Visualization 
    - Typescript 
    - React 
    - Patternfly (Red Hat components library)
    - Perses 
- Container Orchestration 
    - Openshift 
    - Kubernetes 
    - Helm 
- Container Technology 
    - Docker 
    - Podman 
- CommandLine for OpenShift (oc) 

# Soft-Skills and Groups
### WIT WISE (Women in Technology) 
[https://www.thewitnetwork.com/wit_wise_women_in_software_en.php](https://www.thewitnetwork.com/wit_wise_women_in_software_en.php)

#### Women's Leadership Community 
[https://source.redhat.com/communities/diversity_and_inclusion/wlc](https://source.redhat.com/communities/diversity_and_inclusion/wlc)

#### Mental Health and Neurodivergence 
[https://source.redhat.com/about_red_hat/we_are_red_hat/inclusion/diversityinclusioncommunities](https://source.redhat.com/about_red_hat/we_are_red_hat/inclusion/diversityinclusioncommunities)

#### Toast Masters (Public Speaking) 
[https://source.redhat.com/groups/public/openvoice-toastmasters-red-hat](https://source.redhat.com/groups/public/openvoice-toastmasters-red-hat
)

### Affinity Groups sponsored by Red Hat Diversity, Equity, and Inclusion 
[https://redhat.affinities.io/1/app-f1_19l6b08r/home](https://redhat.affinities.io/1/app-f1_19l6b08r/home)
<img width="955" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/41c41138-afea-4d44-94df-4a7a6827fedb">

