# Overview 
"Most of our images are amd64. I suppose the logging team uses x86, but we mostly use linux/amd64 (platform/architecture).

Podman can handle amd64 images, but when it pulls from the repo it tries to pull the architecture of the podman machine, which on M-series macs is arm64. arm64 isn't found, so it then isn't able to pull (edited) 
The podman build will also default to the podman machine's architecture, so when you run podman build without specifying --platform=linux/amd64 it will build darwin/arm64.

That fine if you are about to run the image on your machine, but none of the clusters that we run will use darwin/arm64 so you get a format exe error or something similar to that when you try to run the image in a cluster, since the image is the wrong architecture"

Peter - (https://redhat-internal.slack.com/archives/D06HXJALYTA/p1724342668605939)

# Additional Resources 
- Peter's ARM mac Notes: 
https://docs.google.com/document/d/1KAibZZ4M4OtJ9Wgb-PJWcdmXLGiRzpVUxEss7dYZlxE/edit
- Docker Page about Multi-platform images: https://docs.docker.com/build/building/multi-platform/
<img width="642" alt="image" src="https://github.com/user-attachments/assets/c0718074-28c4-4c96-8afb-057c566cbf56">


### JZ Notes 
- M-series Mac = arm64 
- OpenShift + cluster = amd64 
--- 
If you build an image to be deployed on a cluster with OpenShift, we need to pass Podman the flag `--platform-linux/amd64` to build our image for a Linux CPU architecture (amd64). 
--- 
### images built for arm vs x86
<img width="772" alt="image" src="https://github.com/user-attachments/assets/660dd2f5-b3ae-4c3c-a300-b8b57911185b">

