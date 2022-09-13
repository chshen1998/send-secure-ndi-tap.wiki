# Architecture Overview

SendSecure makes use of Singpass OAuth2 for user authentication and retrieves user information from the Myinfo server.

Client and Server make a socket connection and emit/listen to events from each other. Using sockets allows the requester to get the requestee's information immediately once the requestee have approved of sharing his/her information or receive a timeout notification when the information request has expired.

![Architecture Diagram](images/architecture-diagram.png)

# Database & Caching

## Database
SendSecure uses MongoDB to store transaction logs, when requestee approves information request and sends personal information to the requester. This is for tracking reason and in part of the MyInfo technical requirements.

Information Requests store:
1. Requester uinfin
2. Requestee uinfin
3. Scopes
4. Timestamps

## Caching
SendSecure uses Redis for caching for storing temporary data, such as user data and open rooms.

# Design Considerations




