## Revised Architecture diagram and User Stories

Revised Architecture and user stories can be found on [Home page](https://github.com/airavata-courses/Spark/wiki/Findyournextmovie)

## Overview of the current revision
In this revision of our project, below are the additions: 
1. We have hosted our application on the TACC servers which act as the failover servers. We have used HAProxy to do so. HAProxy is hosted on the IU server by creating a new network. 
2. We have also included the OpenID connect by using Auth0.
3. Blue-Green deployments through Jenkins
4. No new functionalities have been added to the application.

## OpenID Connect
We have used Auth0 to implement OpenID Connect. Auth0 provides a simple way to integrate OAuth and OpenID Connect with the react app and hence it was chosen. For the requirement purposes, Google login has been implemented to achieve the secure login along with the traditional Login-Password sign-up and log-in.  
## Creation of Kubernetes cluster on the TACC instances

## Installation of HAProxy on the spark-haproxy network on IU servers.
We created a separate network to host HAProxy server. We have configured HAProxy to use route requests to backend servers. We are using IU as primary cluster and TACC as secondary cluster. We are using round robin algorithm to route requests to servers. We are using frontend servers as default backend servers. For micro services we are matching start of url to route the requests to correct port number of kubernetes master server. We right now have only one HAProxy server. In future we plan to add more servers to improve the availability. Also to host HAProxy outside of IU and TACC servers so that even if any one of IU or TACC servers are down we will still have HAProxy servers running.

## Blue-Green deployments
We maintaining green blue deployments using Kubernetes. We have separate branches and Jenkins job for green and blue deployments of the service. Every time we are using green deployment branch to push new changes to production servers. Blue deployments will act as backup deployments. In case if we have any issues with green deployment we can change the service selector to use blue deployment. We are using color label and name to distinguish between green and blue deployments. Green and blue 

## Accessing the application:
The application can be accessed using the following ips:
* HAProxy: http://149.165.169.90:80
* IU Datacenter: http://149.165.169.128:30002
* TACC Datacenter: http://129.114.16.136:30002/

Jenkins server: http://149.165.156.198:8080/ (Credentials will be shared when required)