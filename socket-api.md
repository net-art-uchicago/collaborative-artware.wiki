## Table of Contents
1. [Whiteboard](#wb)
   1. [Listeners](#wbl)
      1. [Receive User](#wbru)
      2. [Request to Send Existing Info](#wbrtsei)
      3. [Receive Existing Info](#wbrei)
      4. [Receive Mouse](#wbrm)
      5. [Receive Disconnected User Id](#wbrdui)
      6. [Receive YouTube Update](#wbrytu)
   2. [Emitters](#wbe)
      1. [Broadcast User](#wbbu)
      2. [Send Existing Info](#wbsei)
      3. [Broadcast Mouse](#wbbm)
      3. [Broadcast YouTube Update](#wbbytu)
2. [Computer Lab](#cl)
   1. [New Connection](#bnc)
   2. [Disconnect](#bdc)
   3. [Mouse](#bm)
***

# Whiteboard  <a name="wb"></a>
Below we outline the events that the whiteboard front-end is able to listen for and emit. Each event will include:
* **Event Name:** The name of the event, which is passed as the first argument to `socket.on()` for listeners and `socket.emit()` for emitters.
* **Payload:** The expected data to be emitted/listened for. This also provides the expected types of each attribute in the payload object. Types such as `Base64String` and `PathString` are for clarity only and should be passed in the form of a vanilla JavaScript `String`.
* **Example:** Sample usage for the event. All examples should be consistent with one another and require the setup below. The choice of creating a class for a user, as well as a `Map` to store all the user information is specific to the examples below and not a requirement to use the API.
    ```js
    /* When a new user connects, a socket connection is made */
    socket = io()
    
    /* There exists a User class, which we create an instance of for our own user */
    user = new User(/* various user fields... */)
    
    /* We assign the canvas to a variable so it can later be converted to String */
    canvas = createCanvas(W, H) // (assuming some predefined canvas height and width)
    
    /* We store all users in a Map of userId to User, which we in initialize with our own user */
    users = new Map([user.id, user])
    ```

## Listeners <a name="wbl"></a>

### Receive User <a name="wbru"></a>
When a new user joins, every other client will listen for this event to receive the information of that new user. The object below will be referenced as `User` in later events.

**Event Name:** receiveWhiteboardUser

**Payload:** 
``` ts
{
  id: Number,
  displayName: String,
  brushes: PathString[]
}
```
**Example:** 
```js
/* add new user to 'users' Map */
socket.on('receiveWhiteboardUser', (data) => {
  const newUser = new User(/* fields from data */)
  users.set(newUser.id, newUser)
})
```

### Request to Send Existing Info <a name="wbrtsei"></a>
When a new user joins, the server will request one of the existing clients (at random) to update the new user on that information. Clients will listen to this event and within that handler emit the existing information to that new user using [sendExistingWhiteboardInfo](#wbsei).

**Event Name:** requestToSendExistingWhiteboardInfo

**Payload:**
```ts
{
  socketId: String
}
```
**Example:**

```js
/* send existing info to a new user */
socket.on('requestToSendExistingWhiteboardInfo', (data) => {
  // emit existing info using sendExistingWhiteboardInfo
})
```

### Receive Existing Info <a name="wbrei"></a>
A new user will listen for this event to be updated on the existing information in the whiteboard. `User` below is referring to the payload of [receiveWhiteboardUser](#wbru).

**Event Name:** receiveExistingWhiteboardInfo

**Payload:**
``` ts
{
  canvas64: Base64String,
  existingUsers: User[]
}
```

**Example:**

```js
/* update canvas and 'users' Map based on existing info */
socket.on('receiveExistingWhiteboardInfo', (data) => {
  // loading existing canvas as an image 
  loadImage(data.canvas64, (img) => image(img, 0, 0, W, H))
  // adding existing users to 'users' Map
  data.existingUsers.forEach((userObj) => {
    users.set(userObj.id, new User(/* fields from userObj */))
  })
})
```
### Receive Mouse <a name="wbrm"></a>
Users will listen to this event to receive drawing data as other users are using the whiteboard.

**Event Name:** receiveWhiteboardMouse 

**Payload:** 
``` ts
{
  id: Number,
  pos: { x: Number, y: Number },
  color: String,
  brush: PathString,
  size: Number
}
```

**Example:** 
```js
/* listening for event to draw other users’ brushes */
socket.on('receiveWhiteboardMouse', (data) => {
  loadImage(data.brush, (brushImage) => {
    // update color
    image(brushImage, data.pos.x, data.pos.y, data.size, data.size)
  })
})
```

### Receive Disconnected User Id <a name="wbrdui"></a>
When a user disconnects, the server will send the id of the disconnected user to all other users. With this event, they can handle the deletion of that user.

**Event Name:** receiveDisconnectedUserId 

**Payload:** 
``` ts
{
  id: Number
}
```
**Example:**
``` js
/* removing user who disconnected from 'users' Map */
socket.on('receiveDisconnectedUserId', (data) => {
  users.delete(data.id)
})
```

### Receive YouTube Update <a name="wbrytu"></a>
When another user interacts with the YouTube sound element, this event is used to handle that change.

**Event Name:** receiveYTUpdate

**Payload:** 
``` ts
{
  type: ('load' | 'play' | 'pause'),
  url?: String
}
```
**Example:**
``` js
/* removing user who disconnected from 'users' Map */
socket.on('receiveYTUpdate', (data) => {
  if (data.type === 'play') youTube.elt.play()
  else if (data.type === 'pause') youTube.elt.pause()
  else if (data.type === 'load') youTube.elt.loadVideo(data.url)
})
```

## Emitters <a name="wbe"></a>

### Broadcast User <a name="wbbu"></a>
When a new user joins, they should broadcast their user information to all other clients by emitting this event. 

**Event Name:** broadcastWhiteboardUser

**Payload:** 
``` ts
{
  id: Number,
  displayName: String,
  brushes: PathString[]
}
```

**Example:** 
```js
/* Send new user data to the server */
socket.emit('broadcastWhiteboardUser', {
  id: user.id,
  displayName: user.displayName,
  brushes: user.brushes
})
```
### Send Existing Info <a name="wbsei"></a>
When a user receives a request to send the existing information of a board (via [requestToSendExistingWhiteboardInfo](#wbrtsei), they can emit this event to send the information back. `User` below is referring to the payload of [receiveWhiteboardUser](#wbru).

**Event Name:** sendExistingWhiteboardInfo

**Payload:** 
``` ts
{
  socketId: String, 
  canvas64: Base64String,
  existingUsers: User[],
}
```

**Example:** 
```js

/* send existing info to a new user (in 'requestToSendExistingWhiteboardInfo' handler)  */
// convert 'users' Map to array of objects
const existingUsers = [...users.values()].map((user) => ({ 
  id: user.id,
  displayName: user.displayName,
  brushes: user.brushes
}))
// convert canvas to base64 encoded string
const canvas64 = canvas.canvas.toDataURL()
// send data as well as socketId
socket.emit('sendExistingWhiteboardInfo', { socketId, existingUsers, canvas64 })
```


### Broadcast Mouse <a name="wbbm"></a>
When a user draws on the whiteboard, they can emit this event to broadcast their drawing information to all other users

**Event Name:** broadcastWhiteboardMouse 

**Payload:** 
``` ts
{
  id: Number,
  pos: { x: Number, y: Number },
  color: String,
  brush: PathString,
  size: Number
}
```

**Example:** 
```js
/* emitting the event (in draw function) */
socket.emit('broadcastWhiteboardMouse', { 
  id: user.id,
  pos: { x: mouseX, y: mouseY },
  // other information
})
```

### Broadcast YouTube Update <a name="wbrytu"></a>
When a user interacts with the YouTube sound element, this event is used send that change to everyone else.

**Event Name:** broadcastYTUpdate

**Payload:** 
``` ts
{
  type: ('load' | 'play' | 'pause'),
  url?: String
}
```
**Example:**
``` js
/* removing user who disconnected from 'users' Map */
youTube.elt.addEventListener('videoLoaded', (e) => {
  socket.emit('broadcastYTUpdate', { type: 'load', url: e.detail })
})
```





***

## Computer Lab <a name="cl"></a>

The main things to listen for in the computer lab are **new user connections**, **user disconnections**, and the **user movement** around the lab. But we also have to consider the **state of the desktops** in the computer lab, that is, when a new user connects or a user disconnects, we have to update the view to show that a desktop has been populated/unpopulated. We had discussed ~20 as a cap to the amount of desktops in an instance of a computer lab, so we can start our computer lab with 20 empty desktops and construct our connection/disconnections handlers to pass along data that can be used to update the view of the desktops

A very hacky example of how to do this can be found [here](https://editor.p5js.org/melahi/sketches/kJC1qEuMd) (currently updating and working on pr). The idea is to maintain a Map of desktops with each having a boolean property to decide whether we draw (show the monitor being lit up) it or not. We can also maintain a list of available desktops and shift() off the index number of the desktop whenever there is a new connection and assign it to the user. For disconnects we can push the index number back onto our list and update the map accordingly.

### New Connection <a name="bnc"></a>
A new client should use emit using labConnect to send existing clients their information. Other client should listen for this information to receive it.

**Event Name:** labConnect

**Type:** listen, emit

**Payload:**
```ts
{
  id: Number,
  displayName: String,
  avatar: [body_part1, body_part2,...] String[],
  desktop_id: Number
}
```
**Example**
```js

/* When a new user connects, a socket connection is made */
socket = io.connect(local port/deployment port goes here...)

/* Make a new user object */
user = new User(various user fields...)
/* On the client side, we keep track of all current users on the board and indices of available desktops*/
users = { [user.id]: user }
desktops[user.desktop_id] = true

/* Store user data */
let data = {
  id: user.id,
  displayName: user.displayName,
  avatar : user.avatar,
  desktop_id: user.desktop_id
  /* any other information */
}
  
/* Send this data to the server  */
socket.emit('labConnect', data)
/* Receive new user data */
socket.on('labConnect', (data) => {
  const newUser = new User(...data)
  users[newUser.id] = newUser
  desktops[newUser.desktop_id] = true
}
```

### Disconnect <a name = "bdc"></a>
All clients should listen for labDisconnect to receive the user IDs of any client that leaves the computer lab (whether by timeout or by intention) and also for the ID of the desktop they were using.
**Event Name:** labDisconnect

**Type:** listen, emit

**Payload:**
```ts
{
  id: Number,
  desktop_id: Number
}
```

**Example**

```js
/* Receive the leaver's ID and Desktop ID */ 
socket.on('labDisconnect', (data) => {
  delete user[data.id]
  desktops[data.desktop_id] = false
})
```
### Mouse <a name = "bm"></a>
All clients emit the mouse event when they want their movement to be reflected on the canvas of the other clients. Clients will listen to this event to recreate the other users' movement.

**Event Name:** labMouse

**Type:** listen, emit

**Payload:**
```ts
{
  id: Number,
  pos: { x: Number, y: Number },
  avatar: [body_part1, body_part2,...] String[]
}
```
**Example** 
```js
/* listening for other users' movement */
socket.on('labMouse', (data) => {
  loadImage(data.avatar, (avatarImage) => {
    image(avatarImage, data.pos.x, data.pos.y)
  })
})

/* emitting (draw function) */
socket.emit('labMouse',  {
  id: user.id,
  pos: {x : mouseX, mouseY},
  ...
}
```
