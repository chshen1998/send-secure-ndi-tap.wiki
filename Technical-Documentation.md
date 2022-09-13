# Architecture Overview

For authentication, SendSecure makes use of Singpass OAuth2 for user authentication and retrieves user information from the Myinfo server.

![Architecture Diagram](images/architecture-diagram.png)

# Client & Server Sockets
Client and Server make a socket connection and emit/listen to events from each other. 

## Advantage of Sockets:

Using sockets allows the requester to get immediate updates on the status of his/her opened information request without having to refresh the page

For example, 
1. The requester will receive the requestee's information immediately after the requestee has approved sharing his/her information 
2. The requester will receive a timeout notification when the information request has expired

# Database & Caching

## Database
SendSecure uses MongoDB to store transaction logs, whenever an information request is complete and the requestee personal information is sent to the requester. These transaction logs can be used for disputing potential issue management involving misuse of personal information and is part of the technical requirement of implementing Myinfo into SendSecure.

Each information request transaction log stores the following information:
1. Requester uinfin
2. Requestee uinfin
3. Scopes
4. Timestamps

## Caching
SendSecure uses Redis for caching for storing temporary data, such as user information and information request details. Caching is preferred over a database for these purposes due to faster read and write times, as well as the fact that the data stored in the cache are temporary. The data relating to each information requested stored in the cache is deleted when the information request is either completed or expired. 

# Cloud Hosting

SendSecure uses various AWS services to host on the cloud
1. Frontend: AWS Amplify
2. Backend: AWS EC2
3. Database: AWS EC2
4. Redis: AWS EC2

SendSecure link: https://main.d16toymsnxyjhr.amplifyapp.com/

**IMPORTANT: However, due to the fact that this application is not on-boarded with MyInfo, `http://localhost:3001/callback` is required to be set as the callback url when using authentication with Singpass. As a result, the Authentication with Singpass cannot work when hosted on AWS. To see full working demo of SendSecure, please view my user documentation:** https://github.com/chshen1998/send-secure-ndi-tap/wiki/User-Documentation#demo-video 

![MyInfo FAQ](images/myinfo-qna.png)







