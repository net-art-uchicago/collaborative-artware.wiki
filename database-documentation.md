## Table of Contents <a name="toc"></a>
1. [File Structure](#file_structure)
   1. [User JSON](#user_json)
   2. [BrushData JSON](#brush_json)
   3. [Desktop JSON](#desktop_json)
   4. [Icon JSON](#icon_json)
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
│   |   |   ├── 1
|   │   |   |   ├── 1.json
│   |   |   |   ├── images
│   |   |   |   |   ├── brushes
|   │   |   |   |   |   ├── 1.json
|   |   │   |   |   |   ├── 2.json
│   |   |   |   |   ├── desktops
|   |   |   |   |   |   ├── 1.json
│   |   |   |   |   ├── icons
|   |   |   |   |   |   ├── 1.json
│   |   |   ├── 2
│   |   |   ├── ...
│   |   |   ├── n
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
}
```

## {brush_#}.json: <a name="brush_json"></a>
```js
{
   "brush_id": 1, // brush ID
   "brush_name": "brush 1", // brush name
   "original_name": "user 123, // name of original brush creator
   "original_id": 1, // id of original brush creator
   "link": "../../../../{user_id}/brushes/{brush_id}/{brush_id}.png"
}
```

## {desktop_#}.json: <a name="desktop_json"></a>
```js
{
   "desktop_id": 1, // desktop ID
   "desktop_name": "desktop 1", // desktop name
}
```

## {icon_#}.json: <a name="icon_json"></a>
```js
{
   "icon_id": 1, // icon ID
   "icon_name": "icon 1", // icon name
   "original_name": "user 123, // name of original brush creator
   "original_id": 1, // id of original brush creator
   "link": "../../../../{user_id}/icons/{icon_id}/{icon_id}.png"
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