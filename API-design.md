This document contains all proposed API features offered by the backend, and explanations of each feature. 

Table of Contents

* Public
  1. [/news/:conf](#news-newsconf)
  2. [/info/:conf](#info-infoconf)
  3. [/schedule/:conf](#schedule-scheduleconf) ** TODO**
  4. [/exhibitors/:conf](#exhibitors-exhibitorconf) **TODO**
* Private
  1. [/login](#login-login)
  2. [/user/:id](#user-userid)
  3. [/img](#image-img)
  4. [/edit/conference](#edit-conference-editconference)
  5. [/edit/news](#edit-news-editnews)
  6. [/edit/exhibitors](#edit-exhibitor-list-editexhibitors)
  7. [/edit/schedules](#edit-schedule-editschedule) **TODO*

Public API
------------------------
### News (/news/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing a list of news objects to display on the home page
* Returns: `{ news: [ /* any # of:  */ { title: string, logo: string, text: string } ] }`

### Info (/info/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing info from conference table (name/location/time)
* Returns: `{ ConfName: string, StartDate: date, EndDate: date, Location: varchar }`

### Schedule (/schedule/:conf)
* TBD

### Exhibitors (/exhibitors/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing list of exhibitors
* Returns: `{ exhibitors: [ /* TBD */ ] }`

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
* Proposed HTTP Methods: **POST**
* Body: `{ image: Object }`
* Function: Uses the Imgur API to upload the posted image and return a link which is then used by the frontend / stored by the database. _Note_ no database modification will be made in this route, it will only upload images to the Imgur API and return a link to the frontend
* Returns: `{ link: string }`

### Edit Conference (/edit/conference)
* Proposed HTTP Methods: **PATCH**
* Body: `{ source: unique_id, fields: { /* fields to replace */ } }`
* Function: Checks permissions of user _source_, and if allowed to update (is conference organizer) replace all columns appearing _fields_ with new data supplied by post object
* Returns: `{ status: int }`

### Edit News (/edit/news)
* Proposed HTTP Methods: **POST**
* Body: `{ source: unique_id, news_item: { title: string, text: string, logo: string } }`
* Function: Checks permissions of user _source_, and if allowed to update (is conference organizer) add news_item as a new row in the _news_ table
* Returns: `{ status: int }`

### Edit Exhibitor List (/edit/exhibitors)
* Proposed HTTP Methods: **POST**
* Body: `{ source: unique_id, email: string }`
* Function: Checks permission of user _source_, if allowed (is conference organizer) then adds email to permitted exhibitors
* Returns: `{ status: int }`

### Edit Schedule (/edit/schedule)
* TBD