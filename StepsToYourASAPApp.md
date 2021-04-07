# Build you own ASAP app in _n_ steps

## Step 1: Designing your API
This first step does not concerns us with any communication architecture whatsoever. This first steps brings us to an application programmers interface (API) for you app.

### Step 1.1 - use cases
Users will interact with your application.

Let’s assume a messenger app: User Alice types something in her app e.g. to send a message to her good old buddy Bob. Something happens which is of no concern yet. That's pretty easy and it won't be more complicated. Here is your first task:

**Describe use cases**: What are users meant to do with you applications? The essential use cases will come to you immediately. Write them down. Think briefly about it but do not over- engineer this step. You will miss some use cases most probably. You come back later to this point. No harm done. We are still designing the application.

### Step 1.2 - programmers interface
Uses cases define user actions performed on your application. You have to design and implement a (graphical) user interfaces later. Later, not now.

Now you have to **derive a programmers interface from your use cases** that will serve the later GUI. A send message use case will require a method like ```sendMessage(String message);``` in your GUI-API.

Write it down. Do not seek perfection. A 80 % draft will do. You need to get a _feeling_ of your application in this stage of design.

Note: Some applications have a status. Round based games have. Chess players for instance are either active or passive. Some statuses are set from outside, some are changed by application logic from inside. Messenger applications rarely have a status.

### Step 1.3 - data structures
An object-oriented API usually comprises data structures described by interfaces. A message in a messenger application could have two parts: message an recipient. There are two ways to describe a send method in the interface.

```java
interface MessengerA {
...
    void sendMessage(String recipient, String message) throws Exception;
...
}
```

We could define a message interfaces:
```java
interface Message {
    String getRecipient();
    String getMessage();
}

interface MessengerB {
...
    void sendMessage(Message message) throws Exception;
...
}
```
