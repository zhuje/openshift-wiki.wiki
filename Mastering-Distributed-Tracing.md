# Table of Contents 
Mastering Distributed Tracing by Yuri Shkuro, 2019 edition<br/>
**Introduction**<br/>
Chapter 1 Why Distributed Tracing<br/>
Chapter 2 HodRod (tutorial)<br/>
Chapter 3 Distributed Tracing Fundamentals<br/>
**Data Gathering Problems**<br/>
Chapter 4 Instrumenting OpenTracing(now merged with OpenTelemetry)(tutorial)<br/>
Chapter 5 Instrumenting Async Applications (tutorial)<br/>
Chapter 6 Tracing Standards and Ecosystems<br/>
Chapter 7 Service Mesh<br/>
Chapter 8 Sampling<br/>

# Chapter 1 Why Distributed Tracing 
> "Modern, internet-scale, cloud-native applications are very complex distributed systems. Building them is hard, and debugging them is even harder. The growing popularity of microservices and function-as-service only exacerbates the problem..." (p3)

> "Traditional monitoring tools were designed for monolith systems, observing the health and behavior of a single application instance. They may be able to tell us a story about that single instance, but they know almost nothing about the distributed transaction that passed through it. These tools [metrics and logging] _lack the context_ of the request." (p11)

# Chapter 3 Distributed Tracing Fundamentals 