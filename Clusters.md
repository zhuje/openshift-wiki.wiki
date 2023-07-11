# Spinning up a Cluster with Slack > Cluster Bot
Use Cluster Bot when you want to address an issue in a specific PR, OpenShift version, or platform. The main benefit is that the bot can configure specific parameters on your behalf. <br/>
The Cluster Bot is a way to spin up a temporary cluster that lives for ~1 1/2 hours. <br/>
The cluster will take about ~30 minutes to spin up. It is flaky and will fail to spin up a cluster sometimes, re-try the command. 

1. Sign into your Internal Red Hat account on Slack 
2. Add the `Cluster Bot`app 
3. In the text box ask Cluster Bot to spin up your cluster. The template command is : <br/>
`launch <image_or_versions_or_prs> <options>` <br/>
**image** = container image, <br/>
**version** = OpenShift version ( see [OpenShift Container Platform Docs](https://docs.openshift.com/container-platform/4.13/welcome/index.html) for available versions) <br/>
**prs** = pull requests (launch a cluster containing a specific pull request from the [OpenShift repository](https://github.com/openshift/)) <br/>
**options** = can be platform (e.g aws), architecture and variant (type in `help` into the text box to see full list) <br/>


For example, 
- `launch 4.11 aws`, will spin up a cluster with OpenShift Container Version 4.11 on the platform AWS. 
- `launch openshift/console#12987` (spins up a cluster containing the PR: [openshift/console#12987](https://github.com/openshift/console/pull/12987))
<img width="1440" alt="image" src="https://github.com/zhuje/openshift-wiki/assets/59589720/f94d8516-586d-4d65-bd4d-74f077870527">

