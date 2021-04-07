# Build you own ASAP app in _n_ steps

## Step 1: Design you application
ASAP apps can run without any infrastructure which makes them most resilient and secure. Everything comes with a price, though. Designing an ASAP app is a bit more complex than designing a centralized application.

The later is simple: A server has data and runs algorithms on it. Clients access server functions most probably over Internet. It is a simple approach and easy to implement. ASAP is different. 

### Step 1.1 - getting familiar with ASAP
Make yourself familiar with: [What is ASAP](./WhatIsASAP) and read [section ASAP Peer](./Implement-an-ASAP-application#asap-peer). Come back here when your are done.

### Step 1.2 - use cases
Welcome back. A core element of your ASAP application will be an ASAP peer. Most applications have to deal with two general incidents: 

1) App users interact with your application.
2) You application (with a ASAP peer in it) encounters another one.

That is the most essential difference between centralized and decentralized applications. A user interaction in the former on client side usually triggers an immediate action on server side which often leads to an action on another client. 

Let’s assume a centralized messenger app: User Alice types something in her app (client side). A send action would deliver data to the central server. Applications logic runs on server side which could inform other client application. Another client side could retrieve data from server and present it to its user, e.g. Bob. 

A decentralized messenger is (slightly) different: User Alice would also type something in her app. No difference. This app would store those data locally, though. That is different. Data exchange is made during a peer encounter. (This can be in ad-hoc networks. An encounter can also happen via Internet, see e.g. ASAPHub. ASAP applications are not more slowly be design! The are free to chose their infrastructure by design, though – a slow or fast one).

Here is what you have to do:

**Describe use cases**: What are users meant to do with you applications? The essential use cases will come to you immediately. Write them down. Think briefly about it but do not over- engineer this step. You will miss some use cases most probably. You come back later to this point. No harm done. We are still designing the application.

### Step 1.3 - programmers interface
Uses cases define user actions performed on your application. You have to design and implement a (graphical) user interfaces later. Later, not now.

Now you have to **derive a programmers interface from your use cases** that will serve the later GUI. A send message use case will require a method like ```sendMessage(String message);``` in your GUI-API.

Write it down. Do not seek perfection. A 80 % draft will do. You need to get a _feeling_ of your application in this stage of design.

Note: Some applications have a status. Round based games have. Chess players for instance are either active or passive. Some statuses are set from outside, some are changed by application logic from inside. Messenger applications rarely have a status.

### Step 1.4 - data structures and storage


### Step 1.5 - encounter actions
Designing an ASAP app is designing a protocol – your protocol. A protocol is made up of a few elements: 

* Messages and their structures
* Constraints describing when to send what kind of message
* Rules how to deal with received messages

You have to define your protocol.

