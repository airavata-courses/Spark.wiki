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
1. Sign up/Log in - This microservices lets users sign up or log in to our application. It also plays a key role in session management. This microservice is built in node.js
1. Search a movie by a keyword: This microservice is built in Spring boot. The movie name/string entered in the search field is passed to the Spring Boot microservice which hits the third party API by TMDB and fetches the movies and their limited details based on this searched keyword.
1. Get movie ratings from the user: This microservice mainly interacts with the mysql database for storing the movie ratings entered by users and retrieving the same when the user logs in and visits the same movie page. This microservice is built in Spring boot. 
1. Get Movie recommendations: This microservice is built in Flask. This microservice considers the movies rated by the logged-in user and recommends a few other movies based on the genres of watched movies. If user has not rated any movies, default top rated movies overall are returned as a recommendation.
		
The front end of the application is implemented in React. All these microservices are interacting with the front end are present on different branches.

To clone our project:
`git clone https://github.com/airavata-courses/Spark.git	`

***

### Running the React Server:

`Pre-Requisites `  
`1) Node Installation    `  
    `Mac : $ brew install node `  
             `More Details: http://blog.teamtreehouse.com/install-node-js-npm-mac `  
    `Linux: $ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -  `  
            `$ sudo apt-get install -y nodejs `  
            `More Details: https://nodesource.com/blog/installing-node-js-tutorial-ubuntu/`  

`2) Install the React Application Tool: `  
    `Linux: $ sudo npm install -g create-react-app `  
    `Mac: $ npm install -g create-react-app`  
	`Windows: npm install create-react-app`  

Steps   
`    1) git clone`  
    `2) cd Spark/`  
    `3) Checkout to "" branch : git checkout ""`  
    `4) cd findyournextmovie/`  
    `5) $ npm install`  
    `6) $ npm start`  

***

### Flask Setup:
`Prerequisite: Python3`   
If it's not installed, please install it as given:`  
	`Mac : $ brew install python3`  
	`Linux : follow steps to install python3 at https://docs.python-guide.org/starting/install3/linux/`  
	`Windows: can download from https://www.python.org/downloads/windows/`  
	
`Clone repo for Flask microservice`  
`Checkout the branch - `  
	`git checkout ""`  
`Install Flask dependencies:`  
	`pip install -r requirements.txt`  
`Run the Flask Server:`  
	`python Spark/suggestion/suggestion/suggestion.py`  

***
### Node Setup:
Install Node.js  
	`Mac : $ brew install node `  
	`More Details: http://blog.teamtreehouse.com/install-node-js-npm-mac`  

   `Linux: $ curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - `  
          `$ sudo apt-get install -y nodejs`  
   `More Details: https://nodesource.com/blog/installing-node-js-tutorial-ubuntu/`

To run the Microservice:  
`Clone the repo`  
`Checkout branch: `  
`npm install`  
`run mysql`   

Fire following command with your root password:  
	`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YOUR Password';`  
Create database named movie:  
	`CREATE DATABASE movie;`  
Create table users:  
	`CREATE TABLE users (user_id varchar(36), first_name VARCHAR(20), last_name VARCHAR(20), email VARCHAR(20),  password VARCHAR(100), dob DATE, gender CHAR(1), country VARCHAR(20), created DATE, modified DATE);`  

To run the microservice:  
`cd Spark\findyournextmovie`  
	`node server.js`  