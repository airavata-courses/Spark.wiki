## Revised Architecture diagram and User Stories

Revised Architecture and user stories can be found on [Home page](https://github.com/airavata-courses/Spark/wiki/Findyournextmovie)

## Overview of the current revision
In this revision of our project, below are the additions: 
1. We have hosted our application on the TACC servers which act as the failover servers. We have used HAProxy to do so. HAProxy is hosted on the IU server by creating a new network. 
2. We have also included the OpenID connect by using Auth0.
3. Blue-Green deployments through Jenkins
4. No new functionalities have been added to the application.

## OpenID connect
## Creation of Kubernetes cluster on the TACC instances
## Installation of HAProxy on the spark-haproxy network on IU servers.
## Blue-Green deployments

## Accessing the application:
The application can be accessed using the following ips:
* HAProxy: http://149.165.169.90:80
* IU Datacenter: http://149.165.169.128:30002
* TACC Datacenter: http://129.114.16.136:30002/

Jenkins server: http://149.165.156.198:8080/ (Credentials will be shared when required)
