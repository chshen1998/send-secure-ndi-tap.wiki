# Overview

SendSecure makes use of Singpass OAuth2 for user authentication and Myinfo for retrieving user information.

SendSecure implements Singpass OAuth2 for user authentication and retrieving user information from MyInfo. and sockets to send information from the requestee to the requester.

# System Architecture 

# Database & Caching

## Database
SendSecure uses MongoDB to store all information requests that were approved by the requestee.

Information Requests are stored in the database as:

```
InformationRequest {
    requester_uinfin: String,
    requestee_uinfin: String,
    scopes: String
}
```




