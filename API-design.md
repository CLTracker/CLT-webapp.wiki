This document contains all proposed API features offered by the backend, and explanations of each feature. 

Table of Contents

* Public
  1. [/news](#news-news)
* Private
  1. [/login](#login-login)
  2. [/user/:id](#user-userid)
  3. [/img](#image-img)

Public API
------------------------
### News (/news)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing a list of news objects to display on the home page
* Returns: `{ news: [ /* any # of:  */ { title: string, logo: string, text: string } ] }`

Private API
------------------------
### Login (/login)
* Proposed HTTP Methods: **POST**
* Body: `{ Auth0Token, loginType: string }` ([Auth0Token Example](https://github.com/CLTracker/CLT-webapp/issues/15))
* Function: Checks if user has login privileges from appropriate table, creates user database entry if new, otherwise pulls metadata from database entry and returns token with metadata
* Returns: `{ Auth0Token, user_metadata: [data] } | { Auth0Token } | ErrorCode`

### User (/user/:id)
* Proposed HTTP Methods: **GET**, **PATCH**
* Body(PATCH only): `{ Auth0Token, user_metadata: /* fields */ }`
* Function: 
  * **PATCH**: Modifies user database fields specified in body of request inside user_metadata object
  * **GET**: Returns user data in Auth0Token format with user_metadata appended onto token
* Returns: `{ Auth0Token, user_metadata: [data] }`

### Image (/img)
* Proposed Http Methods: ** POST**
* Body: `{ image: Object }`
* Function: Uses the Imgur API to upload the posted image and return a link which is then used by the frontend / stored by the database. _Note_ no database modification will be made in this route, it will only upload images to the Imgur API and return a link to the frontend
* Returns: `{ link: string }`