## Table of Contents
1. [Whiteboard](#wb)
   1. [New Connection](#wnc)
   2. [Disconnect](#wdc)
   3. [Update](#updog)
2. [Computer Lab](#cl)
***

## Whiteboard  <a name="wb"></a>
Events that are able to be listened for...
### Event: New Connection <a name="wnc"></a>

### Example: New Connection
```js
/* When a new user connects, a socket connection is made */
socket = io.connect(...)

/* Make a new user object */
user = new User(various user fields...)

/* Store user data */
let data = {
  x: user.pos.x
  y: user.pos.y
  /* this could include brushes, avatars etc. */
}
  
/* Send this data to the server */
socket.emit('newConnection', data)
```

### Event: Disconnect <a name = "wdc"></a>

### Example: Disconnect


***

## Computer Lab <a name="cl"></a>