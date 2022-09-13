## Background

Currently, the most popular methods of online communication are through SMS or chat apps such as Telegram and Facebook Messenger. However, the problem with these platforms is security and confidentiality. 

SMS is not encrypted and hence not secure. Malicious individuals can easily gain access to the information being sent through SMS.
For chat apps, although these chat app services do encrypt messages that users send, most chat app platforms will store your messages in their database, which puts the trust in these chat app services to keep our personal data safe.

## Problem Solution

SendSecure is a proposed feature that could be implemented into the Singpass application that will allow Singapore citizens and permanent residents to securely send their Singpass information to trusted people without having to go through and rely on external services. 

Using SendSecure, users can easily log in with Singpass authentication. After logging in, if they (requester) want to retrieve the information of another person (requestee), they can open an information request which will return a generated request code that remains valid for 2 minutes. This request code can be sent to the requestee. The requestee can then log into SendSecure and use the request code to join the information request and approve the personal information from MyInfo to share with the requester. 

## Use Cases

There are many scenarios where SendSecure can be useful. In general, any scenario where one's personal information that is stored by Singpass needs to be shared with a trusted party can utilize SendSecure.

### Use Case Examples
1. Alice is a Junior College student who requires her mother's NRIC and other information to fill up certain school forms. However, Alice's Mother is overseas and is unable to fill up the school forms herself. Alice being aware of the vulnerabilities of SMS, tells her mother about SendSecure. Now with SendSecure, Alice can receive her mother's necessary personal information without the risk of hackers getting hold of her mother's information.

2. Alice and Bob are booking plane tickets for a holiday trip. Alice agreed to help Bob buy the tickets but requires Bob's passport number in order to do so. Instead of Bob sending his passport number to Alice through Facebook Messenger which would store his messages, Bob uses SendSecure to share his passport number with Alice.

## User Experience Diagram

![User Experience Flow Diagram](images/user-flow.png)

## Demo Video

YouTube link: https://youtu.be/L0J9PzdZ3a8 


Currently SendSecure is not being hosted online

