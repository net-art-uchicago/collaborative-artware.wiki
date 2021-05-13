## Table of Contents
1. GET Requests
   1. [Request: {parameter} by ID](#id)
2. POST Requests
***

## File Structure:
```
├── collaborative-artware
|   ├── private
│   |   ├── users
│   |   |   ├── 1
|   │   |   |   ├── 1.json
│   |   |   |   ├── images
│   |   |   |   |   ├── brushes
|   │   |   |   |   |   ├── 1
|   |   │   |   |   |   |   ├── 1.json
|   |   │   |   |   |   |   ├── 1.png
|   |   │   |   |   |   ├── 2
|   |   │   |   |   |   |   ├── 2.json
|   |   │   |   |   |   |   ├── 2.png
│   |   |   |   |   ├── desktops
|   |   |   |   |   |   ├── 1
|   |   │   |   |   |   |   ├── 1.json
|   |   │   |   |   |   |   ├── 1.png
│   |   |   |   |   ├── icons
|   |   |   |   |   |   ├── 1
|   |   │   |   |   |   |   ├── 1.json
|   |   │   |   |   |   |   ├── 1.png
│   |   |   ├── 2
│   |   |   ├── ...
│   |   |   ├── n

```

## user_#.json:
```js
{
   "user_id":"1", // user ID
   "display_name": "test1", // display name
   "username": "test1username", // username
   "password": "48731543817", // password hash
   "avatar": {"head": 1, "eyes": 2, "hair": 5} // avatar
}
```

## brush_#.json:
```js
{
   "brush_id":"1", // brush ID
   "name": "brush 1", // brush name
   "local": false,
   "link": "../../../../{user_id}/brushes/{brush_id}/{brush_id}.png"
}
```

## desktop_#.json:
```js
{
   "desktop_id":"1", // desktop ID
   "name": "desktop 1", // desktop name
}
```

## icon_#.json:
```js
{
   "icon_id":"1", // icon ID
   "name": "icon 1", // icon name
   "local": false,
   "link": "../../../../{user_id}/icons/{icon_id}/{icon_id}.png"
}
```

### Event: Request {parameter} by ID <a name="id"></a>

{id} : user id

{parameter} : specified parameter | Supported Parameters: {'username'}

URL Format: http://localhost:8000/api/users/{id}/{parameter}

Example: http://localhost:8000/api/users/2/username