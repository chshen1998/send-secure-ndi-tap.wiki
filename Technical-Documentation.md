# Architecture Overview

SendSecure makes use of Singpass OAuth2 for user authentication and retrieves user information from the Myinfo server.

Client and Server make a socket connection and emit/listen to events from each other. Using sockets allows the requester to get the requestee's information immediately once the requestee have approved of sharing his/her information or receive a timeout notification when the information request has expired.

Database is used to store transaction logs for potential issue management, e.g. misuse of personal information.

Cache is used to temporarily store user information and information request details. Caching is preferred over a database for these purposes due to faster read and write times, as well as the fact that the data stored in the cache are temporary. The data related to each information requested stored in the cache is deleted when the information request is either completed or expired. 

![Architecture Diagram](images/architecture-diagram.png)

# Database & Caching

## Database
SendSecure uses MongoDB to store transaction logs, whenever an information request is complete and the requestee personal information is sent to the requester. These transaction logs can be used for disputing potential issue management involving misuse of personal information and is part of the technical requirement of implementing Myinfo into SendSecure.

Each information request transaction log stores the following information:
1. Requester uinfin
2. Requestee uinfin
3. Scopes
4. Timestamps

## Caching
SendSecure uses Redis for caching for storing temporary data, such as user data and open rooms.

# Design Considerations




