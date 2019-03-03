## Revised Architecture diagram and User Stories

Revised Architecture and user stories can be found on [Home page](https://github.com/airavata-courses/Spark/wiki/Findyournextmovie)

## Task Accomplished

* Service registry and discovery using Zookeeper
* CI/CD using Jenkins

### Service registry and discovery using Zookeeper

We started implementing zookeeper by writing zookeeper client code separately for each service to register itself to the zookeeper server. We realized that this way we have a lot of redundant code in out micro services. So, We implemented a separate micro-service (ServiceRegistry) to manage zookeeper client code. ServiceRegistry api provides methods for client applications to register and unregister itself and also to discover services running with their respective URI. Each service at the time of booting up registers itself using ServiceRegistry api. Front end uses ServiceRegistry discovery method to find the URI for each service. Individual service communicates to other services by discovering them using the same. 

### CI/CD using Jenkins

We created 6 Jetstream instances. One instance is dedicated to run Jenkins server and zookeeper server. 5 instances are running micro-services and are registered to zookeeper and one instance is running UI code. We created Jenkins file for each service to build and test the code on Jenkins server. And post successful testing, deploy the service on the instance. Jenkins file can be reused to deploy service on new instance as it takes the server ip from environment variable. On Jenkins server we created separate pipelines for each git develop branch. Each pipeline uses Jenkinsfile from the repository as script to build, test and deploy the code by SSH into the instance. Each Git commit and push to develop-* branch triggers respective pipelines and re-deploys the service to the instance.

## Improvements from Project 1

We are working on few enhancement to the project and also trying to implement event driven architecture using Kafka. 

## Steps to run the project

* Jenkins Server is running at http://149.165.156.198:8080 (Please mail us for username and password).
* Add dummy commit to the develop branches (for each microservice) to run Jenkins pipelines (pipeline names correspond to microservice names e.g. "login-build-test-deploy" pipeline is for "login" microservice)
* UI can be accessed on http://149.165.157.231:3000/
* To Deploy services to new VMs, Environment variable needs to be changed on Jenkins server. 

## Any Challenges faced

* We faced issues while setting up Jenkins pipeline as we all were new to it.  
* We faced few issues to install mysql without interaction.  
* Also, setting the IP address for service discovery for each microservice was quite challenging too.