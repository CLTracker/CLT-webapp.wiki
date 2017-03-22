This document contains all proposed API features offered by the backend, and explanations of each feature. 

Table of Contents

* Public
  1. 
* Private
  1. [/login](#/login)

Public API
------------------------

Private API
------------------------
### Login (/login)
* Proposed HTTP Methods: **POST**
* Body: `{ Auth0Token, loginType: string }` ([Auth0Token Example](https://github.com/CLTracker/CLT-webapp/issues/15))
* Function: Checks if user has login privileges from appropriate table, creates user database entry if new, otherwise pulls metadata from database entry and returns token with metadata
* Returns: `{ Auth0Token, user_metadata: [data] } | { Auth0Token } | ErrorCode`