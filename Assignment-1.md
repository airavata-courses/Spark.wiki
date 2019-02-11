# Technologies:
### Microservices:
* 	Node.js
* 	Java/Spring Boot
* 	Python/Flask
	
### Database:
* 	MySQL
	
### Front-end:
* 	React
	
## Microservices:
Presently, we have 4 microservices:

### 1. Sign up/Log in - 
This microservices lets users sign up or log in to our application. It also plays a key role in session management. This microservice is built in node.js
### 2. Search a movie by a keyword: 
This microservice is built in Spring boot. The movie name/string entered in the search field is passed to the Spring Boot microservice which hits the third party API by TMDB and fetches the movies and their limited details based on this searched keyword.
### 3. Get movie ratings from the user: 
This microservice mainly interacts with the mysql database for storing the movie ratings entered by users and retrieving the same when the user logs in and visits the same movie page. This microservice is built in Spring boot. 
### 4. Get Movie recommendations: 
This microservice is built in Flask. This microservice considers the movies rated by the logged-in user and recommends a few other movies based on the genres of watched movies. If user has not rated any movies, default top rated movies overall are returned as a recommendation.
		
The front end of the application is implemented in React. All these microservices are interacting with the front end are present on different branches.

To clone our project:
`git clone https://github.com/airavata-courses/Spark.git	`


### Flask Setup:
Prerequisite: `Python3`   
If it's not installed, please install it as given:  
	Mac : `$ brew install python3`  
	Linux : follow steps to install python3 at https://docs.python-guide.org/starting/install3/linux/  
	Windows: can download from https://www.python.org/downloads/windows/  
	
1) Clone repo for Suggestion micro-service -   
        `git clone https://github.com/airavata-courses/Spark.git Spark-suggest`
2) Checkout the branch -  
	`git checkout develop-suggestion_service`  
3) Install Flask dependencies:  
	`pip install -r Spark-suggest/suggestion/requirements.txt`  
4) Run the Flask Server:  
	`python Spark-suggest/suggestion/suggestion/app.py`  

***

### Node Setup for Login micro service:
Install Node.js  
   Mac : `$ brew install node `  
	More Details: http://blog.teamtreehouse.com/install-node-js-npm-mac  

   Linux: `$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - `  
          `$ sudo apt-get install -y nodejs`  
          More Details: https://nodesource.com/blog/installing-node-js-tutorial-ubuntu/  
   Windows: Download and install the node.js package from https://nodejs.org/en/download/  

Install mysql:  
   Mac : `$ brew install mysql`  
   Linux: `sudo apt-get update, sudo apt-get install mysql-server`
   More Details: https://dev.mysql.com/doc/refman/8.0/en/installing.html  
   Windows: Follow installation guidelines mentioned at https://dev.mysql.com/doc/workbench/en/wb-installing-windows.html  
   
To run the Login Microservice:  
1) Clone the repo-
       `git clone https://github.com/airavata-courses/Spark.git Spark-login`  
2) Checkout branch- `git checkout develop-login_service`  
3) Change directory- `cd Spark-login\findyournextmovie` 
4) Install node-modules: `npm install`  
5) Open mysql command prompt 
6) Fire following command with your root password:  
	`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YOUR Password';`  
7) Create database named movie:  
	`CREATE DATABASE movie;`  
8) Create table users:  
	`CREATE TABLE users (user_id varchar(36), first_name VARCHAR(20), last_name VARCHAR(20), email VARCHAR(50),  password VARCHAR(100), dob DATE, gender CHAR(1), country VARCHAR(20), created DATE, modified DATE);`
9) Change Password in credentials file: `constants/credentials.js`  
9) To run the microservice:  
	`npm start` 
 
***

### Running Spring boot Search Microservice:
Install Java
    `https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html`
Install Maven
     Mac: `brew install maven`
     Linux and windows: `https://maven.apache.org/download.cgi`

1) Clone the repo-
       `git clone https://github.com/airavata-courses/Spark.git Spark-search`  
2) Checkout branch: `git checkout develop-search_service'  
3) Change the directory: `cd Spark-search/search`  
4) Run command to maven install: `mvn install`
5) Run command to start application: `mvn spring-boot:run`
***

### Running Spring boot Rating micro-service:
1) Clone the repo-
       `git clone https://github.com/airavata-courses/Spark.git Spark-rating`  
2) Checkout branch: `git checkout develop-user_rating_management_service`  
3) Change the directory: `cd Spark-rating/rating`
4) Change mysql password in application.properties file:
         path =  `src/main/resources/application.properties`  
  (If you are running the service then change the spring.jpa.hibernate.ddl-auto to update.)
5) Run command to maven install: `mvn install`
6) Run command to start application: `mvn spring-boot:run`

***
### Running the React Server (Front End) :

Pre-Requisites  
1) Node Installation      
    Mac : `$ brew install node `  
             More Details: http://blog.teamtreehouse.com/install-node-js-npm-mac   
    Linux: `$ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -  `  
            `$ sudo apt-get install -y nodejs `  
            More Details: https://nodesource.com/blog/installing-node-js-tutorial-ubuntu/  
    Windows: Download and install the node.js package from https://nodejs.org/en/download/

2) Install the React Application Tool:   
    Linux: `$ sudo npm install -g create-react-app `  
    Mac: `$ npm install -g create-react-app`  
    Windows: `npm install create-react-app`  

Steps   
1) Clone the repo-
       `git clone https://github.com/airavata-courses/Spark.git Spark-UI`   
2) Checkout branch: `develop-react_UI` 
3) Change the directory: `cd Spark-UI/findyournextmovie/`  
4) Install node modules: `npm install`  
5) Start the application: `npm start`  

***