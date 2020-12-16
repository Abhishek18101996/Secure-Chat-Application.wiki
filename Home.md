## Introduction
The main aim behind the development of the project is to create a chat application for a Movie Rental Shop. The chat application will convey the communication between the shop administrator and the registered customers of the shop.
The customers through chat application may ask for help for getting a particular DVD of a newly released movie or an old movie which he wants. 
Although the main motive of the chat application is to assist customers in getting the information for a particular DVD of the required language besides this the customer is free to give his feedback over the customer service provided by the administrator.
## Objective
The objective behind developing this chat application for the shop is to primarily provide assistance to the customer to help them know about a particular DVD he wants. Besides,  the customer is free to provide his/her suggestion about the service provided by the shop through communication in the chat.
The objective is to provide ease to the customers to buy the DVDs of their preferred choice and enhance the customer service of the shop too.
And also the administrator may use chat application to give a note of reminder to his customers that he/she had borrowed a particular type of DVD on a particular date and its due date is up by soon next or the day after tomorrow and warn them that if they failed to present the DVD in the shop on or before the due date they might be charged as per the daily basis of some rupees per day.

![Class Diagram](https://user-images.githubusercontent.com/25953950/102331592-0cb6cd00-3fb1-11eb-8076-ffd34faab933.png)

## Methodology
The whole code consists of two PHP files- 
Index.php and Server.php
### Index.php 
It is built to design the chat application layout i.e it usually designs our chat application webpage using CSS, divides the body of our webpage using HTML, and verifies the data entered by the user using javascript.
In CSS it defines the layout of the panel, message box, text area (the area where name and message are texted and the send button). It also provides some backgrounds to our divisions of the webpage to look it more attractive.
The use of HTML in this code is limited but it is helpful because due to div tags used in the HTML code we could divide the whole webpage into areas such as panel, text-box, message area, and the send button.
The javascript used in this chat application verifies the data entered by the server or the client. It also creates a shortcut to send the messages by just pressing the enter key.
### Server.php
This is the code that establishes the connection between the server and the client and enables sending and receiving messages between the server and the client.
Server.php uses functions like socket_create to establish a connection, socket_bind to connect it with the clients. It also accepts multiple clients to communicate with the server. If a client abruptly closes the webpage then the server prints a particular message that the device via which the client was communicating has lost the connection.
The connection is established via a handshaking protocol
## Special Features
* Message can be send by just pressing the enter key i.e, the send button need not be pressed every time to send the message
* The chat window can adjust according to the display size that is the window will automatically resize when the display size becomes small for eg in the case of mobiles.
* The theme can be changed according to the preference into light or dark theme.
* Automatic scrolling is provided which becomes very beneficial when the number of messages increase.
* It can provide connection to any number of clients.
* The chat application doesn’t require any internet access.

![Chat Windown Desktop](https://user-images.githubusercontent.com/25953950/102331988-851d8e00-3fb1-11eb-8bb2-14d7c36b3ca3.png)

![Chat Window Mobile](https://user-images.githubusercontent.com/25953950/102332109-ae3e1e80-3fb1-11eb-83df-2f8639d9e36b.png)

## Future Scope
* Database can be used to maintain a record of the chat history.
* Unicode can be used for sending emoticons.
* Media files and documents can be attached and send.
* Security can be provided by adding a login page.
### PBL Outcome
      We have got a better understanding of the TCP/IP protocol. It also enabled us to learn more about socket programming, PHP, CSS, JavaScript.
 