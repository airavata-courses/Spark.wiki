## Kubernetes and JMeter

## Revised Architecture diagram and User Stories

Revised Architecture and user stories can be found on [Home page](https://github.com/airavata-courses/Spark/wiki/Findyournextmovie)

## Task Accomplished
* Dockerizing the microservices
* Implementing Kubernetes to demonstrate Fault Tolerance
* Capacity testing to demonstrate load balancing using JMeter

### Dockerizing the microservices
Since Kubernetes require the services to be containerized, we started with Dockerizing all the microservices on their respective VMs. Once this was ready, we deployed the services on these containers using Jenkins pipelines. We used Docker Hub to store the container images and these images were pushed to respective VMs.

### Implementing Kubernetes to demonstrate Fault Tolerance

