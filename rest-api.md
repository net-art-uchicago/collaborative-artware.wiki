## File Structure:
```
├── collaborative-artware
|   ├── private
│   |   ├── users
│   |   |   ├── 1.json
│   |   |   ├── 2.json
│   |   |   ├── ...
│   |   |   ├── n.json
│   |   ├── images
│   |   |   ├── brushes
│   |   |   ├── desktops
│   |   |   |   ├── icons
```

## user_#.json:
```js
{
   "id":"1", // user ID
   "display_name": "test1", // display name
   "username": "test1username", // username
   "password": "48731543817", // password hash
   "avatar": {"head": 1, "eyes": 2, "hair": 5} // avatar
}
```

## Table of Contents
1. GET Requests
   1. [Request: {parameter} by ID](#id)
2. POST Requests
   1. [Post: {parameter} by ID](#idpost)
   2. [Post: {parameter} by BRUSH](#brushpost)
***

### Event: Request {parameter} by ID <a name="id"></a>

{id} : user id

{parameter} : specified parameter | Supported Parameters: {'username'}

URL Format: http://localhost:8000/api/users/{id}/{parameter}

Example: http://localhost:8000/api/users/2/username

### Event: Post {parameter} by ID <a name="idpost"></a>

{id} : user id

{parameter} : specified parameter | Supported Parameters: {'username'}

### Event: Post {parameter} by BRUSH <a name="brushpost"></a>