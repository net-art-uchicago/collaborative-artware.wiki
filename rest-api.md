## JSON Data Format (todo)
Query Parameters: 'id', 'username'...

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