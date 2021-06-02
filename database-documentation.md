## Table of Contents <a name="toc"></a>
1. [File Structure](#file_structure)
   1. [User JSON](#user_json)
2. [GET Requests]
   1. [Get Brushes](#brushes)
3. [POST Requests]
   1. [Login](#login)
   2. [New Brush](#newbrush)

***

## File Structure: <a name="file_structure"></a>
```
├── collaborative-artware
|   ├── private
│   |   ├── user_data
|   │   |   ├── 1.json
│   |   |   ├── 2.json
│   |   |   ├── ...
│   |   |   ├── n.json
│   |   ├── user_images
│   |   |   ├── 1
|   │   |   |   ├── 1.json
│   |   |   |   ├── images
│   |   |   |   |   ├── brushes
|   │   |   |   |   |   ├── 1.png
|   |   │   |   |   |   ├── 2.png
│   |   |   |   |   ├── desktops
|   |   |   |   |   |   ├── 1.png
│   |   |   |   |   ├── icons
|   |   |   |   |   |   ├── 1.png
│   |   |   ├── 2
│   |   |   ├── ...
│   |   |   ├── n

```

## {user_#}.json: <a name="user_json"></a>
```js
{
   "user_id": 1, // user ID
   "display_name": "test1", // display name
   "username": "test1username", // username
   "password": "48731543817", // password hash
   "avatar": {"head": 1, "eyes": 2, "hair": 5} // avatar
   "brushes": {"name": "brush name", "path": "private/user_images/{id}/brushes/{name}.png"} // brushes
   "desktops": {"name": "desktop name", "path": "private/user_images/{id}/desktops/{name}.png"} // desktops [TODO]
   "icons": {"name": "icon name", "path": "private/user_images/{id}/icons/{name}.png"} // icons [TODO]
}
```

## BrushData <a name="brushes"></a>
**(GET)** `/api/brushdata`

This endpoint is used to retrieve a user's brushes

RESPONSE:

if there was an error
```js
{
  error: "error message"
}
```
otherwise
```js
{
  message: "retrieved brushes"
}
```
[Back to Top](#toc)

-------

## Login <a name="login"></a>
**(POST)** `/api/login`

This endpoint is used to authenticate a user into the app

REQUEST:
- **username**: [String] a unique user's username
- **password** [String] users's password

RESPONSE:

if there was an error
```js
{
  error: "error message"
}
```
otherwise
```js
{
  message: "access granted"
  data = { username: user.username }
}
```
[Back to Top](#toc)

## NewBrush <a name="newbrush"></a>
**(GET)** `/api/newbrush`

This endpoint is used to retrieve a user's brushes

REQUEST:
- **brush**: [String] brush stamp
- **name** [String] brush name

RESPONSE:

if there was an error
```js
{
  error: "error message"
}
```
otherwise
```js
{
  message: "new brush success"
}
```
[Back to Top](#toc)


-------