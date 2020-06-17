# Sockets

_Sam de Kanter worked on this topic_

If javascript is enabled in the browser we use socket.io to make chatting with other matches real time

## Socket.io

## Setting up socket io

<!-- requires -->

### Servers side

```js
const socketIo = require('socket.io');
const sharedsession = require('express-socket.io-session');

const io = socketIo.listen(server);
// Use sessions inside sockets
io.use(sharedsession(session));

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

### Client side

Inside the html we require

```html
<!-- This path is made accesable by socket.io -->
<script src="/socket.io/socket.io.js"></script>
<script src=" js/script.js"></script>
```

Inside script.js

```js
// Incomming data
socket.on('message', (data) => {
  console.log(data);

  // add incomming message to chat
  messageSection.innerHTML += `
  <div class="message messageRecieve">
      <p>
          ${data.trim()}
      </p>
  </div>
  `;

  messageSection.scrollTop = messageSection.scrollHeight;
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

  messageSection.scrollTop = messageSection.scrollHeight;

  // emit data to all users in the same room exepct you
  socket.emit('message', data);
  msg.value = '';
});
```
