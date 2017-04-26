This document contains all proposed API features offered by the backend, and explanations of each feature. 

Table of Contents

* Public
  * [/news/:conf](#news-newsconf)
  * [/info/:conf](#info-infoconf)
  * [/schedule/:conf](#schedule-scheduleconf)
  * [/exhibitors/:conf](#exhibitors-exhibitorconf)
* Private
  * [/login](#login-login)
  * [/user/:id](#user-userid)
  * [/user/exhibitors/:conf](#user-userexhibitorsconf)
  * [/img](#image-img)
  * [/edit/conference/:conf](#edit-conference-editconferenceconf)
  * [/edit/news/:conf](#edit-news-editnewsconf)
  * [/edit/exhibitors/:conf](#edit-exhibitor-list-editexhibitorsconf)
  * [/edit/schedules/:conf](#edit-schedule-editscheduleconf) **TODO**

Public API
------------------------
### News (/news/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing a list of news objects to display on the home page
* Returns: `[ /*any # of:*/ { title: string, logo: string, text: string, author: string } ]`
* * [x] Implemented

### Info (/info/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing info from conference table (name/location/time)
* Returns: `{ ConfName: string, StartDate: date, EndDate: date, Location: varchar }`
* [x] Implemented

### Schedule (/schedule/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing list of schedule event objects
* Returns: `[ /*any # of*/ { "start": string, "end": string, "name": string, "color": Object, "resizable": Object, "draggable": boolean }]`
* * [ ] Implemented

### Exhibitors (/exhibitors/:conf)
* Proposed HTTP methods: **GET**
* Body: None
* Function: Returns a JSON object containing list of exhibitors
* Returns: `{ exhibitors: [ /* TBD */ ] }`
* * [x] Implemented

Private API
------------------------
### Login (/login)
* Proposed HTTP Methods: **POST**
* Body: `{ Auth0Token, loginType: string, conference: string }` ([Auth0Token Example](https://github.com/CLTracker/CLT-webapp/issues/15))
* Function: Checks if user has login privileges from appropriate table, creates user database entry if new, otherwise pulls metadata from database entry and returns token with metadata
* Returns: `{ user_data } | ErrorCode`
* * [x] Implemented

### User (/user/:id)
* Proposed HTTP Methods: **GET**, **PATCH**
* Body(PATCH only): `{ in_user_data }`
* Function: 
  * **PATCH**: Modifies user database fields specified inside `in_user_data`
  * **GET**: Returns user data in json_format
* Returns: `{ user_data }`
* * [x] Implemented

### User (/user/exhibitors/:conf)
* Proposed HTTP Methods: **GET**
* Function: 
  * **GET**: Returns list of all exhibitor **users** for a conference
* Returns: `[ /* any # of:  */ { email: string, name: string, company: string }]`
* * [x] Implemented

### Image (/img)
* Proposed HTTP Methods: **POST**
* Body: `{ image: Object }`
* Function: Uses the Imgur API to upload the posted image and return a link which is then used by the frontend / stored by the database. _Note_ no database modification will be made in this route, it will only upload images to the Imgur API and return a link to the frontend
* Returns: `{ link: string }`
* * [ ] Implemented

### Edit Conference (/edit/conference/:conf)
* Proposed HTTP Methods: **PATCH**
* Body: `{ source: unique_id, fields: { /* fields to replace */ } }`
* Function: Checks permissions of user _source_, and if allowed to update (is conference organizer) replace all columns appearing _fields_ with new data supplied by post object
* Returns: `{ status: int }`
* * [x] Implemented

### Edit News (/edit/news/:conf)
* Proposed HTTP Methods: **POST**, **DELETE**
* Body: `{ source: unique_id, news_item: { title: string, text: string, logo: string, author: string } }`
* Function: Checks permissions of user _source_, and if allowed to update (is conference organizer) add news_item as a new row in the _news_ table
* Returns: `{ status: int }`
* * [x] Implemented

### Edit Exhibitor List (/edit/exhibitors/:conf)
* Proposed HTTP Methods: **POST**
* Body: `{ source: string, email: string }`
* Function: Checks if source is allowed, then adds email and conference_id to permitted exhibitors table
* Returns: `[ /*any # of:*/ { title: string, logo: string, text: string, author: string } ]`
* * [x] Implemented

### Edit Schedule (/edit/schedule/:conf)
* Proposed HTTP methods: **PATCH**
* Body: `[ */any # of*/ { "start": string, "end": string, "name": string, "color": Object, "resizable": Object, "draggable": boolean }]`
* Function: Returns a JSON object containing list of schedule event objects
* Returns: `[ */any # of*/ { "start": string, "end": string, "name": string, "color": Object, "resizable": Object, "draggable": boolean }]`, or error
* * [ ] Implemented