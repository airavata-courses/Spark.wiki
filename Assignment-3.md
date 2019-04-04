## Kubernetes and JMeter

## Revised Architecture diagram and User Stories

Revised Architecture and user stories can be found on [Home page](https://github.com/airavata-courses/Spark/wiki/Findyournextmovie)

The app can be accessed using the link: http://149.165.169.128:30002/

Jenkins server is running on: http://149.165.156.198:8080/

For the develop branches and guidelines on Dummy commits for the peer review, please visit [Milestone 2](https://github.com/airavata-courses/Spark/wiki/Assignment-2)

## Task Accomplished
* Dockerizing the microservices
* Implementing Kubernetes to demonstrate Fault Tolerance
* Capacity testing to demonstrate load balancing using JMeter

### Dockerizing the microservices
Since Kubernetes require the services to be containerized, we started with Dockerizing all the microservices on their respective VMs. Once this was ready, we deployed the services on these containers using Jenkins pipelines. We used Docker Hub to store the container images and these images were pushed to respective VMs.

### Implementing Kubernetes to demonstrate Fault Tolerance
We started with Kubernetes by first installing it on one of the local machines and once, we got the hold of it, we created a separate Jetstream instance for maintaining the Kubernetes server (master). First, we tried using Minikubes to create the cluster but soon we realized that Minikubes works for a single machine cluster. Thus, we studied kubeSpray and kubeadm. We used kubeadm. Other VMs joined the kubernetes master using kubeadm join command and registered themselves as the slaves with the master. Then deployed these services with 3 replicas. 

### Capacity testing to demonstrate load balancing using JMeter
We tested the capacity limits of the microservices using JMeter. We first tested it for 3 instances and later for 5 instances. There was a significant increase in throughput when the number of slaves was increased.

### Login Service:  
When used 3 instances:  
[[images/jmeter/login-response-3000-30-3.PNG]]  
[[images/jmeter/login-graph-3000-30-3.PNG]]  
  
When used 5 instances:  
[[images/jmeter/login-response-3000-30-5.PNG]]  
[[images/jmeter/login-graph-3000-30-5.PNG]]  

As can be seen, there's a significant increase in throughput when there is an increase in the number of replicas.
Also, the error rate is down to 0% when 5 replicas are used.

Since, login uses the Post api call, increase in the error rate is observed for 7000 users and above.

****

### Search Service
[[images/jmeter/search_3000_30.JPG]]
[[images/jmeter/search_3000_30_summary.JPG]]

[[images/jmeter/search_3000_30_5.JPG]]
[[images/jmeter/search_3000_30_summary.JPG]]

****

### Suggestion Service
[[images/jmeter/suggestion_3000_30_5.JPG]]
[[images/jmeter/suggestion_3000_30_summary.JPG]]

[[images/jmeter/suggestion_3000_30_5.JPG]]
[[images/jmeter/suggestion_3000_30_summary.JPG]]
****

## Challenges faced

**Kubernetes:** We faced issues when we were trying to access the individual services from the front end as we were not sure how can we avoid using any particular IP address and use the service name instead. Later, we got to know that since UI code is present on the client browser, we have to use the Kubernetes Master 's external IP and the port to access it. Also, we spent some time on understanding the Minikube only to realize later that Minikube works for single machine cluster.  

**JMeter:** We faced an issue of number of Java threads that were being created while running the test cases. Later, we realized that this issue exists on Mac systems and hence, we switched to Windows system.
