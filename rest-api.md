## Table of Contents <a name="toc"></a>
1. [File Structure](#file_structure)
2. [GET Requests]
   1. [Get Brushes](#brushes)
3. [POST Requests]
   1. [Login](#login)
   2. [New Brush](#newbrush)
   3. [Create User](#createuser)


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

## Create User <a name="createuser"></a>
**(POST)** `/api/createuser`

This endpoint is used to create a new user

REQUEST:
- **id**: [String] user's id
- **username** [String] user's username
- **display_name** [String] user's display name
- **password** [String] user's password
- **head** [String] user's avatar head
- **eyes** [String] user's avatar eyes
- **hair** [String] user's avatar hair

RESPONSE:

if there was an error
```js
{
  error: "unable to create user"
}
```
otherwise
```js
{
  message: "user successfully created"
}
```


[Back to Top](#toc)


-------