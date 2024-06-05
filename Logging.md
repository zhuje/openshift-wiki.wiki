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

# JZ Notes -- Local Development 
0. Prerequisites
- check docker is running with the command `docker ps`
- <img width="536" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/786ca1db-5da1-4c21-b423-fd7e2e83552a">

1. Run Loki locally at :3100. 
     - Git Clone: [https://github.com/jgbernalp/containers-playground](https://github.com/jgbernalp/containers-playground) 
     - `cd containers-playground` 
     - `docker-compose up` 
     - <img width="730" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/0193388b-4114-42b6-9b41-3b2a80c08772">
2. Check Loki is running locally via Grafana at port :3000
    - point your browser at http://localhost:3000
    - on the Grafana UI go to the hamburger menu and click `Explore` to view LogQL querier 
    - <img width="1437" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/17f10709-564d-4375-a791-39f0764c5e01">
3. Start the Logging-view-plugin 
    - git clone [https://github.com/openshift/logging-view-plugin](https://github.com/openshift/logging-view-plugin)
    - `cd logging-view-plugin`
    - ```
       // Navigate into the the repo `logging-view plugin`

      // in the frist terminal
      make start-backend

      // in a second terminal 
      make start-frontend

      // in third terminal 
      // to select a sepcific OCP version image pass the env_var
      // CONSOLE_IMAGE="quay.io/openshift/origin-console:4.11" \
      // make start-console
      make start-console 

      ``` 
     - <img width="1805" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/bfb9828f-c556-4dd7-91e3-aa9379da96fe">
     - point your browser at `http://localhost:9000` to see OpenShift and logging-view-plugin running locally 
     - <img width="1440" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/bf24bf34-b4cd-477e-8f92-ccbb410204a6">

 ### Historical Context 
Slack: https://redhat-internal.slack.com/archives/C03EPFR2BAR/p1690524232474499?thread_ts=1690514957.245309&cid=C03EPFR2BAR
PR: https://github.com/openshift/logging-view-plugin/pull/129

