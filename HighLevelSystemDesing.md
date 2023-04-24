# Review APP High level system design

### Content index

- [Definitions and requirements of business](./RequirementsOfBusiness.md)
- [Requirements of the system](#requirements-of-the-system)
- [Definitions and Acronyms](#definitions-and-acronyms)
- [Overview](#overview)
- [Scope](#scope)
	- [Uses cases](#uses-cases)
	- [Out of Scope (Not supported)](#out-of-scope-not-supported)


### Requirements of the system

Just design the system of backend, not the frontend

**Review Lecture**
- Just get content of reviews **GET**
- ***Thousand of users(1000+ readers)*** can see the reviews
- They must be able to see the reviews around the world
- Response time must be less than **10 seconds**
- In case, the reviews is more  than **100** reviews, the response should be paginated
- What's going on if the server is down? (Cache, CDN, etc)

**Review Publisher**
- Create, edit and remove reviews of cameras (**POST**, **PUT**, **DELETE**)
- **10 Users** can create reviews
- Service must be available 24/7 
- Review publisher must be able to authenticate (**Login** and **Logout**, **JWT**, **Register**)
- Review publisher must be able to upload images
- Response time must be less than **300 seconds**
- **10 and 20 reviews** per day (No needs a lot of resources)
- Publishers just can create reviews in **America Sur**

### Definitions and Acronyms
- API: application program interface
- Readers: Users that just read the reviews
- Publishers: Users that create, edit and remove reviews

### Overview



### Scope

#### Uses cases
- As a **publisher** I want to login and logout in the system
- As a **publisher** I want to recover my password if I forgot it
- As a **publisher** I want to create and upload a review of a camera
- As a **publisher** I want to edit reviews of a camera after I published it
- As a **publisher** I want to delete reviews of a camera after I published it
- As a **reader** I want to read reviews of a camera
- As a **reader** I don't need to login to read reviews

#### Out of Scope (Not supported)
- No needs to support users(**readers**) to create reviews - **Review publisher**
- Not support users(**publishers**) to create reviews in another continent = **Review publisher**
- As a **publisher** admin I want to create, edit and remove users
- As a **publisher** admin I want to create, edit and remove roles
- As a **publisher** I'd like to give feedback to reviews