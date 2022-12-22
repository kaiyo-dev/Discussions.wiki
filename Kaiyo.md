# Introduction

Kaiyo is a tool which makes your day-to-day CD practices easier and hassle-free. It sits on top of the cloud providers and controls the deployment lifecycle of your application, resource management, access control and more.

Modern systems running at a high scale require a lot of effort in setting up and maintaining an infrastructure which sustains all the containers running under the hood. With that, there are a lot of things that need to be taken care of like deployments, rollbacks, recurring optimisation, monitoring, access control, secrets management, etc. This is where Kaiyo steps in by providing an additional layer of control where each of these factors are simplified to a great extent by avoiding the need for a user to understand multiple concepts and the separate integration of different technologies. But it does so in a way that the user isn’t devoided of fine grained control over the components.

The need to finely tune your resources on a cloud to save on your cloud bills is taken care of by Kaiyo by leveraging server less deployments and dynamic upscaling/downscaling with bare minimum metrics input from the user. To summarise, it’s an all-in-one tool to manage your application on cloud.

Some key features of Kaiyo:
* Easy deployments. 🚀
* Hassle-free rollbacks. ◀️
* Enterprise grade logging and monitoring.📈
* Resource access control. 🔐
* Secrets management. 🔑
* Dynamic upscaling/downscaling with bare minimum user inputs. 😎

....and more.

# Kaiyo.dev Serverless CD


# Getting Started 

To get started with using Kaiyo deployment platform, you need a couple of things. 

1. An AWS/GCP account 
2. An IAM role or a service account for kaiyo to access to setup and deploy code. 
3. A linux or MAC machine to use the CLI 

Once you have this you are ready to start using kaiyo. 

### Creating a workspace. 

Creating a workspace will spin up a serverless K8s system on your cloud account as well as download and install all the necessary tools required for scalable infra-system. This includes installing ingresses, metric-collection service and load-balancers. 

Creating a workspace require about 15 minutes and it is completely serverless which means when there is no load on the system it will tune it self to minimum settings and with load scale up without any configuration (Kaiyo takes care of it) 

### Creating a Service Deployment. 

Creating a Service Deployment will require 
1. A Docker Image (image should be accessible via a port)
2. Minimum running configuration (CPU/Memory)
3. Environment var (if required) 

YAML for deployment -
```yml
deploymentName: {{deployment_name}} 
organisationId: {{your_org_id}}
workspaceName: {{your_workspace_name}}
image: {{image_name}}:{{image_tag}}
ports:
  port: 80 # donot change this
  targetPort: {{image_host_port}}
  protocol: TCP # do not change this
replicas: 1 # minimum number of server replica at any given point '
envVariables:
  {{key}}: {{variable}}
computeResources:
  minCpu: {{minimum_cpu}}m # per instance to start up the server 
  maxCpu: {{maximum_cpu}}m # per instance for vertical scaling  
  minMem: {{minimum_memory}}Mi # per instance to start up the server 
  maxMem: {{maximum_memory}}Mi # per instance for vertical scaling  
  minReplica: 1 # minimum instances required 
  maxReplica: 3 # maximum instances required at full scale 
  scalingFactor:
    scaleType: cpu # scaling server based on 
    utilization: {{scaling_percentage}}% # percentage of resource utilisation before scales 
```

### Demo

This video shows cluster creation and how to do a deployment using Kaiyo.dev console

[![IMAGE_ALT](https://img.youtube.com/vi/hofnqppuVsU/0.jpg)](https://www.youtube.com/watch?v=hofnqppuVsU)

# FAQ(s)

### How much cost saving to expect ?
According to our benchmarking, Kaiyo can provide around 50% cost savings on cloud infrastructure. Although, this can vary in accordance with the low-level implementation of the application.

### How do you guarantee SLA ?
* Availability : 99.999%.
* IST time deployment support.
* Consultation for migration of new applications to Kaiyo.

### What value does it add to day-to-day engineering ?
* Almost Zero Devops with no-code approach. 
* Does all the heavy-lifting for CD with very minimal engineering effort.
* Management and Monitoring is highly simplified.
* Easily pluggable with existing cloud resources. One can use the same cloud provider accounts to deploy applications. No need for any extra efforts for migrations.

### Is it compatible with existing CI tools ?
Yes, it is compatible. One can easily integrate it with all  well known CI frameworks/tools existing in the market.

