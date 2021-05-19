## Table of Contents
1. [Whiteboard](#wb)
   1. [New Connection](#wnc)
   2. [Disconnect](#wdc)
   4. [Mouse](#wm)
   5. [Get and Send Existing Info](#wgs)
2. [Computer Lab](#cl)
   1. [New Connection](#bnc)
   2. [Disconnect](#bdc)
   3. [Update](#cup)
***

## Whiteboard  <a name="wb"></a>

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
socket = io.connect(...)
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

The main things to listen for in the computer lab are **new user connections**, **user disconnections**, and the **user movement** around the lab. But we also have to consider the **state of the desktops** in the computer lab, that is, when a new user connects or a user disconnects, we have to update the view to show that a desktop has been populated/unpopulated. We had discussed ~20 as a cap to the amount of desktops in an instance of a computer lab, so we can start our computer lab with 20 empty desktops and construct our connection handler to assign the user to an available desktop. 

A very hacky example of how to do this can be found [here](https://editor.p5js.org/melahi/sketches/kJC1qEuMd)! Here we build out a grid of desktop objects in setup and use information from a user connection to update the fields of an available desktop object.

### Event: New Connection <a name="bnc"></a>
As we discussed above, when a new user joins the computer lab we not only have to emit data about the user but also the new state of the desktops.
### Example: New Connection
```js
/* Let's make some arrays to keep track of our users */
let users = []
/* When a new user connects, a socket connection is made */
socket = io.connect(local port/deployment port goes here...)

/* Make a new user object */
user = new User(various user fields...)
/* Add the user to our list of users */
users.push(user)

/* Store data */
let data = {
  x: user.pos.x,
  y: user.pos.y,
  desktops: desktops
  /* this could include brushes, avatars etc. */
}
  
/* Send this data to the server  */
socket.emit('newConnection', data)
```

### Event: Disconnect <a name = "bdc"></a>

```js
delete
```
