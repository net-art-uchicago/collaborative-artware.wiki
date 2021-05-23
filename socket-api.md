## Table of Contents
1. [Whiteboard](#wb)
   1. [Emitters](#wbe)
      1. [Broadcast User](#wbbu)
      2. [Send Existing Info](#wbsei)
      3. [Broadcast Mouse](#wbbm)
   2. [Listeners](#wbl)
      1. [Receive User](#wbru)
      2. [Request to Send Existing Info](#wbrtsei)
      3. [Receive Existing Info](#wbrei)
      4. [Receive Mouse](#wbrm)
      5. [Receive Disconnected User Id](#wbrdui)
2. [Computer Lab](#cl)
   1. [New Connection](#bnc)
   2. [Disconnect](#bdc)
   3. [Mouse](#bm)
***

## Whiteboard  <a name="wb"></a>

### Emitters <a name="wbe"></a>

#### Broadcast User <a name="wbbu"></a>
**Event Name:** broadcastWhiteboardUser

**Payload:** 
``` ts
{
  id: Number,
  displayName: String,
  brushes: String[] (paths)
}
```

**Example:** 
```js
/* When a new user connects, a socket connection is made */
socket = io()
/* Make a new User object */
user = new User(/* various user fields... */)

/* Store user data */
let data = {
  id: user.id,
  displayName: user.displayName,
  brushes: user.brushes
}
  
/* Send new user data to the server */
socket.emit('broadcastWhiteboardUser', data)
```
#### Send Existing Info <a name="wbsei"></a>

#### Broadcast Mouse <a name="wbbm"></a>

### Listeners <a name="wbl"></a>

#### Receive User <a name="wbru"></a>
**Event Name:** receiveWhiteboardUser

**Payload:** 
``` ts
{
  id: Number,
  displayName: String,
  brushes: String[] (paths)
}
```
**Example:** 
```js
/* On the client side, we keep track of all current users on the canvas */
users = new Map()

socket.on('receiveWhiteboardUser', (data) => {
  const newUser = new User(/* fields from data */)
  users.set(newUser.id, newUser)
})
```

#### Request to Send Existing Info <a name="wbrtsei"></a>

#### Receive Existing Info <a name="wbrei"></a>

#### Receive Mouse <a name="wbrm"></a>




### New Connection <a name="wnc"></a>
A new client should use emit using **new connection** to send existing clients their user information. Other clients should listen for this information to receive it.

**Event Name:** whiteboardConnection 

**Type:** listen,emit

**Payload:** 
``` ts
{
  id: Number,
  displayName: String,
  brushes: String[] (paths)
}
```
We will reference this payload as `User` in later socket events.

**Example:** 
```js
/* When a new user connects, a socket connection is made */
socket = io.()
/* Make a new User object */
user = new User(various user fields...)
/* On the client side, we keep track of all current users on the canvas */
users = { [user.id]: user }
/* Store user data */
let data = {
  id: user.id
  displayName: user.displayName
  /* this could include any other info */
}
  
/* Send new user data to the server */
socket.emit('whiteboardConnection', data)
/* Receive data from new user */
socket.on('whiteboardConnection', (data) => {
  const newUser = new User(...data)
  users[newUser.id] = newUser
})
```

### New Disconnect <a name = "wdc"></a>
All clients should listen to **new disconnect** to receive the user IDs of any client that leaves the whiteboard.

**Event Name:** whiteboardDisconnect 

**Type:** listen

**Payload:** 
``` ts
{
  id: Number
}
```
**Example:**
``` js
/* Receive id from a user who left */
socket.on('whiteboardDisconnect', (data) => {
  delete users[data.id]
})
```

### Mouse <a name="wm"></a>
All clients will emit the *mouse* event when they want their movement to be reflected in the canvas of other clients. Clients will listen to this event to recreate their movement/drawing.

**Event Name:** whiteboardMouse 

**Type:** listen,emit

**Payload:** 
``` ts
{
  id: Number,
  pos: { x: Number, y: Number },
  fill: [r, g, b, a] Number[],
  brush: String (path),
  brushSound: String (path),
  dim: { x: Number, y: Number },
  mousePressed: Boolean // only if we want to show their cursor or other non-drawing movements
}

```
**Example:** 
```js
/* listening for event to draw other users’ brushes */
socket.on('whiteboardMouse', (data) => {
  loadImage(data.brush, (brushImage) => {
    // update color
    image(brushImage, data.pos.x, data.pos.y, data.dim.x, data.dim.y)
  })
})

/* emitting the event (in draw function) */
socket.emit('whiteboardMouse', { 
  id: user.id,
  pos: { x: mouseX, y: mouseY },
  mousePressed: mouseIsPressed,
  ...
})
```


### Get and Send Existing Info <a name="wgs"></a>
Any of the clients will listen for **send existing info** event in order to send the current canvas state and present users to a new client. They will then emit this information back through **get existing info**, which the new client will listen for.

<table>
<tr>
<th> Event Name </th>
<th> Type </th>
<th> Payload </th>
</tr>
<tr>
<td> sendExistingWhiteboardInfo </td>
<td> listen </td>
<td> 

``` ts
{
  socketId: String
}
```

</td>
</tr>
<tr>
<td> getExistingWhiteboardInfo </td>
<td> listen, emit </td>
<td>

``` ts
{
  socketId: String,
  existingUsers: { [id: String]: User },
  canvas: String,
}

```
</td>
</tr>
</table>

**Example:** 
```js
/* assigning canvas to a variable so it can later be converted to String */
canvas = createCanvas(W, H) // (assuming some predefined canvas height and width)

/* send existing info to a new user */
socket.on('sendExistingWhiteboardInfo', (socketId) => {
  // convert canvas to base64 to send
  const canvas64 = canvas.canvas.toDataURL()
  // send data as well as socketId
  socket.emit('getExistingWhiteboardInfo', { socketId, existingUsers: users, canvas64 })
})

// receive info for existing users, which you will only do if you just joined
socket.on('getExistingWhiteboardInfo', ({ existingUsers, canvas64 }) => {
  // loading existing canvas as an image 
  loadImage(canvas64, (img) => image(img, 0, 0, W, H))
  // adding existing users to 'users' object
  users = { ...users, ...existingUsers }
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
