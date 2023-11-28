# Review APP Low level design system

### Content index

- [Definitions and requirements of business](./RequirementsOfBusiness.md)
- [Requirements of the system](#requirements-of-the-system)
- [Architecture of the system](#architecture-of-the-system)
- [Modeling of data](#modeling-of-data)
- [Desing database and configuration](#desing-database-and-configuration)
- [Testing](#testing)
- [CI/CD Integration](#cd-integration)

### Requirements of the system

Just design the system of backend, not the frontend

**Review reader**
- Just get content of reviews **GET**
- ***Thousand of users(1000+ readers)*** can see the reviews
- They must be able to see the reviews around the world
- Response time must be less than **10 seconds**
- In case, the reviews is more  than **100** reviews, the response should be paginated
- What's going on if the server is down? (Cache, CDN, etc)

**Review publisher**
- Create, edit and remove reviews of cameras (**POST**, **PUT**, **DELETE**)
- **10 Users** can create reviews
- Service must be available 24/7 
- Review publisher must be able to authenticate (**Login** and **Logout**, **JWT**, **Register**)
- Review publisher must be able to upload images
- Response time must be less than **300 seconds**
- **10 and 20 reviews** per day (No needs a lot of resources)
- Publishers just can create reviews in **America Sur**


### Architecture of the system

**Load Balancer**
- [Nginx](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/) or HAProxy
- Local: Nginx with Docker
- Production: Azure Load Balancer

**Horizontal Container**
- Local: [Docker](https://www.docker.com/)
- Production: Azure Container App

**ReviewReader**:
- Tecnologies: [FastAPI](https://fastapi.tiangolo.com/lo/), [Pydantic](https://docs.pydantic.dev/latest/#example), [Python 3.11](https://docs.python.org/3/) and [aioredis](https://aioredis.readthedocs.io/en/latest/)
- Local: Python with Docker
- Production: Azure container App
- Cache
  - Local: [Redis](https://redis.io/) with Docker
  - Production: Azure Cache for redis
- Database
  - Local: [MongoDB](https://www.mongodb.com/) NoSQL with Docker
  - Production: MongoDB NoSQL

**ReviewPublisher**:
- Technologies: [Django Rest Framework](https://www.django-rest-framework.org/), [Django](https://www.djangoproject.com/) and [Python 3.10](https://docs.python.org/3/), [Django redis](https://github.com/jazzband/django-redis)
- Local: Python with Docker
- Production: Azure app service
- Cache
  - Local: [Redis](https://redis.io/) with Docker
	- Production: Azure Cache for redis
- Database:
	- Local: [MySQL](https://dev.mysql.com/doc/refman/8.0/en/) with Docker
	- Production: Azure MySQL Database
  
**Authentication**:
- Technologies: [Django Rest Framework](https://www.django-rest-framework.org/), [Django](https://www.djangoproject.com/) and [Python 3.10](https://docs.python.org/3/), [Django redis](https://github.com/jazzband/django-redis) and [JWT authentication](https://github.com/jazzband/djangorestframework-simplejwt)
- Local: Python with Docker
- Production: Azure functions
- Cache
  - Local: [Redis](https://redis.io/) with Docker
	- Production: Azure Cache for redis
- Database:
	- Local: [MySQL](https://dev.mysql.com/doc/refman/8.0/en/) with Docker
	- Production: Azure MySQL Database


**Service of migration**:
- Technologies: [PHP 8.2](https://www.php.net/), [Mongo PHP Library](https://github.com/mongodb/mongo-php-library), [MySQL PHP Library](https://github.com/abhishekgahlot/mysql-to-mongo) and [Composer](https://getcomposer.org/)
- Local: PHP with Docker
- Production: Azure functions
### Modeling of data - Entities

**ReviewReader**

Entity Reader:





**ReviewPublisher**

Entity Review:

| Entity Review 	|			
| --------------- |
| Id            	|
| Title         	|
| Subtitle      	|
| Body          	|
| Images Entity[] |
| Videos Entity[] |
| Lens Entity[]   |
| Camera Entity[]	|
| Date            |
| Author Entity[]   |
| Date created    |
| Date updated		|

| Entity Images |
| ------------- |
| Id            |
| Title         |
| Description   |
| Credit        |
| Date created  |
| Date updated  |
| Author Entity[] |

| Entity Video 	|
| ------------- |
| Id            |
| Title         |
| Description   |
| Source        |
| Slug					|	
| Video name 		|
| Media id			|
| Credit 				|
| Date created  |
| Date updated  |
| Author Entity[] |

| Entity Camera |
| ------------- |
| Id						|
| Model name 		|
| Version name 	|
| Description 	|
| Links relationship[] |
| Max resolution |
| Sensor size 	|
| Effective pixels |
| Storage types |
| Screen size 	|
| Images Entity[] |
| Videos Entity[] |
| Auhor Entity[] 	|
| Date created |
| Date updated |		

| Entity Lens |
| ----------- |
| Id 					|
| Model name 	|
| Version name |
| Description |
| Links relationship[] |
| Max resolution |
| Sensor size |
| Effective pixels |
| Images Entity[] |
| Videos Enity[]	|
| Author Entity[]	|
| Date created |
| Date updated |

| Author Entity |
| ------------- |
| Id 						|
| Name 					|
| Username 			|					

**Authentication**

| User Entity - usrlogin 		             |
| -------------------------------------- |
| id Id 							                   |
| id_author	Id Author			               |
| username - Username				             |
| Email Address 	                       |
| usr_password - Password				         |
| last_login - Last login			           |
| hashing_id - hashing_algorithm Entity  |
| id_usrlogin - usrlogininfo Entity      |
| confirmation_token - Confirmation token |
| token_generation_tiem - Token generation time |
| email_validation_status_id - email_validation_status Entity |
| password_recovery_token - Password recovery token |
| password_recovery_token_generation_time - Password recovery token generation time |
| date_created - Date created            |
| date_updated - Date updated            |

| hashing_algorithm Entity |
| ------------------------ |
| hashing_id - Hashing Id  |
| hashing_name - Hashing Name |

| User usrlogininfo Entity       |
| ------------------------------ |
| id - Id 											 |
| id_usrlogin - Id userlogin		 |
| name - Name										 |
| lastname - Lastname					   |		
| number - Number								 |
| country - Country 				     |
| date_created - Date created		 |
| date_updated - Date updated		 |

| User email_validation_status   |
| ------------------------------ |
| email_validation_status_id - Id |
| status_description							|

- **Password** should be **hashed** and their hashing algorithm should be stored in the database
- **hashing_algorithm** entity will save the type of hashing algorithm
- **usrlogininfo** entity will save the information of the user, like name, lastname, etc
- **email_validation_status** entity will save the type of status that user can have.
- 
#### Email confirmation
The way to do this verfication is through a random and unique token, long enough so that it cannot be guessed by brute force. It sends this token to the email address included in the URL pointing to the verification page of the application.

The user must access that URL and the application must verify that the token is valid and that it has not expired. If everything is correct, the user is marked as verified and can access the application.

#### Password recovery

This is done by requesting a USER id, actually email address, validating the user ID corresponds to an active user and sending the user a email with a random token.

The token must be short lived since its mere existence implies a security risk


### Desing database and configuration

**Review Publisher**


**Review Reader**

**Auth**



### Testing - Plan de pruebas

### CI/CD Integration





