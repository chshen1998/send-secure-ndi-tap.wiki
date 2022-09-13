# Overview

SendSecure makes use of Singpass OAuth2 for user authentication and Myinfo for retrieving user information.

SendSecure implements Singpass OAuth2 for user authentication and retrieving user information from MyInfo. and sockets to send information from the requestee to the requester.

# System Architecture 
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




