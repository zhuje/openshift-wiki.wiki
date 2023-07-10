### Why do we use plugins? 
To have an independent extension of the OpenShift Console Platform. It allows code to be more modular and allows us to change/release code in a different cadence than the console. 

### Openshift Console 
[https://github.com/openshift/console/](https://github.com/openshift/console/)

### Plugin Template 
[https://github.com/openshift/console-plugin-template](https://github.com/openshift/console-plugin-template)

### OpenShift Observability UI Plugins 

Dynamic Plugin | Associated Operator | PM contact | Eng Contact | UXD Contact | git repo(Link) | Plugin ID (for telemetry)
-- | -- | -- | -- | -- | -- | --
Logging | Loki | Vanessa Martini | Gabriel Bernal | Foday Kargbo | https://github.com/openshift/logging-view-plugin | logging-view-plugin
Monitoring | Thanos\Prometheus | Vanessa Martini | Andrew Pickering | Foday Kargbo | https://github.com/openshift/monitoring-plugin | monitoring-plugin
Tracing* | Jaeger |  Vanessa Martini | -- | Foday Kargbo | https://github.com/zhuje/tracing-console-plugin | --

*plugin is still in progress 
