# Plugins Overview 
### Why do we use plugins? 
To have an independent extension of the OpenShift Console Platform. It allows code to be more modular and allows us to change/release code in a different cadence than the console. 

### Plugin Template 
Use this template as a base to create new plugins. <br/>
[https://github.com/openshift/console-plugin-template](https://github.com/openshift/console-plugin-template)

### OpenShift Observability UI Plugins 
PM Contact | UXD Contact 
-- | -- 
Vanessa Martini | Foday Kargbo

Dynamic Plugin | Associated Operator  | Eng Contact | git repo(Link) |
-- | -- | -- | -- | 
Logging | Loki | Gabriel Bernal  | https://github.com/openshift/logging-view-plugin 
Monitoring | Thanos\Prometheus | Andrew Pickering |  https://github.com/openshift/monitoring-plugin 
Tracing* | Jaeger | -- | https://github.com/zhuje/tracing-console-plugin 
Dashboard | No Operator -- this allows custom dashboards | Gabriel Bernal | https://github.com/openshift/console-dashboards-plugin

*plugin is still in progress 

## Creating New Plugins 

### Plugin Template 
Use this template as a base to create new plugins. <br/>
[https://github.com/openshift/console-plugin-template](https://github.com/openshift/console-plugin-template)




## Supplemental Information

### Openshift Console 
[https://github.com/openshift/console/](https://github.com/openshift/console/)

### Dynamic plugin SDK 
Provides the plugin API, types and utilities used by dynamic plugins at runtime. <br/>
[https://github.com/openshift/dynamic-plugin-sdk](https://github.com/openshift/dynamic-plugin-sdk)
