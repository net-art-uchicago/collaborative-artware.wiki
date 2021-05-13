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
|   │   |   |   ├── 1
|   |   │   |   |   ├── 1.png
|   |   │   |   |   ├── 2.png
|   │   |   |   ├── 2
|   │   |   |   ├── n
│   |   |   ├── desktops
│   |   |   ├── icons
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
***

### Event: Request {parameter} by ID <a name="id"></a>

{id} : user id

{parameter} : specified parameter | Supported Parameters: {'username'}

URL Format: http://localhost:8000/api/users/{id}/{parameter}

Example: http://localhost:8000/api/users/2/username