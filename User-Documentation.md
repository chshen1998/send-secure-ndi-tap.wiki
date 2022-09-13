## Problem Statement & Background

Currently, the most popular methods of sharing information online are through SMS or chat apps like Telegram, Whatsapp and Facebook Messanger. However, the problem with these platforms is security and confidentiality. 

SMS is not encrypted and hence not secure. Hackers can easily gain access to the information being sent through SMS.
Chat apps although encrypted, most chat app platforms will store your messages in their database for between 24 hours or even years. This puts the trust o the chat app services to keep our personal data safe.

## Solution

SendSecure is a proposed feature that could be implemented into the Singpass application that will allow Singapore citizens and permanent residents to securely send their Singpass information to trusted people without having to go through external parties. 

Using SendSecure, users can easily log in with Singpass authentication. After logging in, if they (requester) want to retrieve the information of another person (requestee), they can open an information request which will return a generated request code that remains valid for 2 minutes. This request code can be sent to the requestee. The requestee can then log into SendSecure and use the request code to join the information request and approve the personal information from MyInfo to share with the requester. 

SendSecure implements MyInfo OAuth2 for user authentication and retrieving user information and sockets to send information from the requestee to the requester.
