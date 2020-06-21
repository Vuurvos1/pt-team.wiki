# Sockets

_Sam de Kanter worked on this topic_

If javascript is enabled in the browser we can make use of web sockets which enables us to send and receive chat messages in real-time.

## Socket.io

Socket.io is a package that enables real-time bidirectional and event-based communication. It is relatively simple in use and is fast. Socket.io consists of 2 parts, a server-side node JS part, and a client-side JavaScript library.

## Setting up socket io

You can install socket.io using NPM by entering `npm i socket.io` in the terminal. If you want to use sessions in combination with your sockets you will also need express-socket.io-session which you can install by using `npm i express-socket.io-session`.

Inside the server file we need to require these 2 packages.
```js
const socketIo = require('socket.io');
const sharedsession = require('express-socket.io-session');

// Get socket io to listen to the server
const io = socketIo.listen(server);

// Use sessions inside sockets
io.use(sharedsession(session));
```

Because we used `socketIo.listen(server)` we now get acces to the socket.io client side code which we can require by including some code inside our html
```html
<script src="/socket.io/socket.io.js"></script>
```

### Servers side

```js
io.on('connection', (socket) => {
  console.log(`A new client connected: ${socket.id}`);

  // Join the right chatroom
  const socketRoom = socket.handshake.session.chatroom;
  socket.join(socketRoom);

  socket.on('message', (data) => {
    const sender = socket.handshake.session.user._id;

    const databaseData = {
      sender: sender,
      content: data.message,
      time: new Date(),
    };

    // send to database
    db.get()s
      .collection('chats')
      .updateOne(
        {
          _id: ObjectId(socketRoom),
        },
        { $push: { messages: databaseData } }
      );

    socket.to(socketRoom).emit('message', data.message);
  });

  socket.on('disconnect', () => {
    console.log('Client has disconnected');
  });
});
```

### Client side JavaScript

```js
// Incomming data
socket.on('message', (data) => {
  // add incomming message to chat
  messageSection.innerHTML += `
  <div class="message messageRecieve">
      <p>
          ${data.trim()}
      </p>
  </div>
  `;
});

// Outgoing data
sendMsg.addEventListener('click', (e) => {
  // cancel defealt submit event
  e.preventDefault();

  const data = {
    message: msg.value.trim(),
  };

  messageSection.innerHTML += `
    <div class="message messageSend">
        <p>
            ${data.message}
        </p>
    </div>
    `;

  // emit data to all users in the same room exepct you
  socket.emit('message', data);
  msg.value = '';
});
```



## Sources 
Socket.io. (n.d.). Socket.IO — Chat. Retrieved June 20, 2020, from https://socket.io/get-started/chat/

Wikipedia contributors. (2020, April 18). Socket.IO. Wikipedia. https://en.wikipedia.org/wiki/Socket.IO