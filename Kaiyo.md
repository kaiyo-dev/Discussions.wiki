# Introduction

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

# Pricing 