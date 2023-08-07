# Logging Plugin for Openshift Observability 
Adds a `Logs` tab under the `Observability` section. It provides a input field to query logs. The input field accepts [LogQL queries](https://grafana.com/docs/loki/latest/logql/) for Loki. 
<img width="1367" alt="Screenshot 2023-08-07 at 12 00 27 PM" src="https://github.com/zhuje/openshift-wiki/assets/59589720/a63b2f76-2dc9-49b8-849a-c4a29b799a31">


# Repository
[https://github.com/openshift/logging-view-plugin](https://github.com/openshift/logging-view-plugin)

# OFFICAL Local Development 
[https://github.com/openshift/logging-view-plugin/pull/129](https://github.com/openshift/logging-view-plugin/pull/129)
The following is a snip from README.md:

> ### Running locally
> Make sure you have loki running on `http://localhost:3100`
Use the testing docker-compose to spin up loki, promtail and the proper tenant based routing that [LokiStack](https://docs.openshift.com/container-platform/4.13/logging/cluster-logging-loki.html) uses.

```
$ docker-compose -f hack/docker-compose/docker-compose.test.yml up
```

### JZ Notes -- Local Developmetn 
Prerequisites 
- docker is running `docker ps`

1. Run Loki locally at :3100. 
     - Git Clone: [https://github.com/jgbernalp/containers-playground](https://github.com/jgbernalp/containers-playground) 
     - `cd containers-playground` 
     - `docker-compose up` 
     - <img width="730" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/0193388b-4114-42b6-9b41-3b2a80c08772">


