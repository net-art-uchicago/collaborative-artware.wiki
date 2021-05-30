## Table of Contents <a name="toc"></a>
1. [File Structure](#file_structure)
2. [GET Requests]
   1. [Brushes](#brushes)
3. [POST Requests]
   1. [Login](#login)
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

## Brushes <a name="brushes"></a>
**(GET)** `/api/brushes`

This endpoint is used to retrieve a user's brushes

REQUEST:
- **username**: [String] a unique user's username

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
}
```
[Back to Top](#toc)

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
}
```
[Back to Top](#toc)


-------