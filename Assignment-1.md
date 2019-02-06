**# Technologies:**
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

### Flask Setup:
Prerequisite: Python3
If it's not installed, please install it as given:
	Mac : $ brew install python3
	Linux : follow steps to install python3 at https://docs.python-guide.org/starting/install3/linux/
	Windows: can download from https://www.python.org/downloads/windows/
	
Clone repo for Flask microservice
Checkout the branch - 
	git checkout ""
Install Flask dependencies:
	pip install -r requirements.txt
Run the Flask Server:
	python Spark/suggestion/suggestion/suggestion.py