## Login
**(POST)** `/api/loign`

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
  message: "successfully logged in"
}
```



-------

## Table of Contents
1. [File Structure](#file_structure)
2. [GET Requests]
   1. [Request: {parameter} by ID](#id)
3. [POST Requests]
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


### Event: Request {parameter} by ID <a name="id"></a>

{id} : user id

{parameter} : specified parameter | Supported Parameters: {'username'}

URL Format: http://localhost:8000/api/users/{id}/{parameter}

Example: http://localhost:8000/api/users/2/username