## JSON Data Format (todo)
# File Structure:
├── collaborative-ware
|   ├── private
│   |   ├── users
│   |   |   ├── user_1.json
│   |   |   ├── user_3.json
│   |   |   ├── user_n.json

# user_#.json:
{
   "id":"1", []: # user ID
   "display_name": "test1",
   "username": "test1username",
   "password": "artdude1password",
   "avatar": {"head": 1, "eyes": 2, "hair": 5}
}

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