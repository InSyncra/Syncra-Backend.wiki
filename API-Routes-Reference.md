**_All Syncra API routes are prepended with `/api/{currentAPIVersion}` (Example: /api/v1/projects/:projectId)_**

## Standardized API Response
All requests, with exception to [Nonexistent Routes](#Nonexistent-Routes) and request body validation errors (see [Accounts Endpoints](#Accounts-Endpoints)) will return the following json
```json
{
  "data": any[] | object | null,
  "error": string | null,
  "success": boolean (depends on data or error being given)
}
```

### Current API Version
- `v1`: Initial API Design

### Nonexistent Routes
Routes that are not listed or routes with the incorrect request method will return a 404 error as such:

```json
{
    "data": null
    "title": "Not Found",
    "error": "Error data",
    "status": 404,
    "success": false
    "stack": "Stack trace error if in development mode"
}
```

### User Authentication
Endpoints that require a current user to be logged in.

- **Request**: Endpoints that require authentication
     - Headers:
         - Content-Type: application/json (optional)
         - Authorization: `Bearer <Provided Clerk token>` (This is required now)
     - Body: None

- **Error Response**:
    - Status Code: 401 Unauthorized
    - Headers:
        - Content-Type: application/json
    - Body:
        ```json
        {
            "data": null,
            "error": "error data"
            "status": 401,
            "title": "Unauthorized"
            "stack": "Stack track error if in development mode"
        }
        ```

### User Authorization
All endpoints that require user authentication in addition to being the current user with permissions to perform the action.

All endpoints that require user authentication in addition to being the current user with permissions to perform the action.

- Request: Endpoints that require authorization
- Error Response:
- Status Code: 403 Forbidden
- Headers:
    - Content-Type: application/json
- Body:
    ```json
    {
        "data": null,
        "success": false
        "error": "Forbidden"
    }
    ```

## Accounts Endpoints
### Create Account / Signup
#### POST /auth/signup
- Require Auth: `False`
- Request:
    - Body:
        ```json
        "firstName": "required",
        "lastName": "required",
        "nickname": "optional",
        "username": "required",
        "email": "required",
        "birthdate": "required",
        "profession": "optional",
        "skillLevel": "optional",
        "avatar": "optional",
        "bio": "optional",
        "githubUrl": "optional"
        ```
- Response:
    - `Success`:
        - Status: 201 Created
        - Body:
            ```json
            "data": {
                "id": "cuid()",
                "firstName": "John",
                "lastName": "Doe",
                "email": "john.doe@email.com",
                "username": "johndoe",
                "nickname": "johnny | null",
                "birthdate": "1990-01-01",
                "profession": "Software Engineer | null",
                "skillLevel": "Intermediate | null",
                "clerkId": "(provided by Clerk)"
                "avatar": "https://example.com/avatar.jpg | null",
                "bio": "I love coding | null",
                "githubUrl": "https://github.com/johndoe | null",
                "createdAt": "2025-02-20T14:30:00.000Z",
                "updatedAt": "2025-02-20T14:30:00.000Z"
            },
            "success": true,
            "error": null
            ```
    - `Error: User exists with same email or username`
        - Status: 400 Bad Request
        - Body:
            ```json
            "error": "User already exists"
            ```
    - `Error: Request Body Validations`
        - Status: 400 Bad Request
        - Body:
            ```json
            {
                "data": 
                "title": "Missing or invalid parameters"
                "errors": [
                    "Invalid email",
                    "Username is required",
                    "First Name is required",
                    "Last Name is required",
                    ...etc
                ]
            }
            ```
### Account Login
#### POST /auth/login
- Require Auth: `False`
- Request:
    - Route: `POST /accounts/login`
    - Body:
        ```json
        {
            "credential": "username or email",
            "password": "password"
        }

        ```
- Response:
    - `Success`:
        - Status: 200 OK
        - Body:
            ```json
            {
                "message": "User logged in successfully"
            }
            ```
        - JWT Token will be sent in the `Authorization` header and added to client browser
    - `Error: Invalid Credentials`:
        - Status: 401 Unauthorized
        - Body:
            ```json
            {
                "error": "Invalid credentials"
            }
            ```
    - `Error: Request Body Validations`:
        - Status: 400 Bad Request
        - Body:
            ```json
            {
                "error": "Missing or invalid parameters"
                "errors": [
                    "Email or username is required",
                    "Credential must be a valid email or username"
                    "Password must be at least 8 characters long"
                    "Password is required"
                ]
            }
            ```
### Account Logout
#### DELETE /auth/logout
- Require Auth: `False`
- Request:
    - Body: None
- Response:
    - Status: 200 OK
    - Body:
        ```json
        {
            "message": "User logged out successfully"
        }
        ```

## User Specific Endpoints

### Get All Users
#### GET /accounts

- Require Auth: `False`
- Request:
    - Body: None
- Response:
    - Status: 200 OK
    - Body:
        ```json
        {
            [
                {
                "id": "cuid()",
                "firstName": "John",
                "lastName": "Doe",
                "email": "john.doe@email.com",
                "username": "johndoe",
                "nickname": "johnny | null",
                "birthdate": "1990-01-01",
                "profession": "Software Engineer | null",
                "skillLevel": "Intermediate | null",
                "avatar": "https://example.com/avatar.jpg | null",
                "bio": "I love coding | null",
                "githubUrl": "https://github.com/johndoe | null",
                "createdAt": "2025-02-20T14:30:00.000Z",
                "updatedAt": "2025-02-20T14:30:00.000Z"
                },

                {... + more users}
                
            ]
        }
        ```

### Get User by ID
#### GET /accounts/:id
- Require Auth: `False`
- Request:
    - Body: None
- Response:
    - Status: 200 OK
    - Body:
    ```json
    {
        {
                "id": "cuid()",
                "firstName": "John",
                "lastName": "Doe",
                "email": "john.doe@email.com",
                "username": "johndoe",
                "nickname": "johnny | null",
                "birthdate": "1990-01-01",
                "profession": "Software Engineer | null",
                "skillLevel": "Intermediate | null",
                "avatar": "https://example.com/avatar.jpg | null",
                "bio": "I love coding | null",
                "githubUrl": "https://github.com/johndoe | null",
                "projects": [
                    {
                        "id": "cuid()",
                        "title": "Project 1",
                        "description": "This is a project",
                        "thumbnailUrL": "imgurl.com | null",
                        "githubUrl":

                    }
                ]
                "createdAt": "2025-02-20T14:30:00.000Z",
                "updatedAt": "2025-02-20T14:30:00.000Z"
                }
    }
    ```
### Update User Account
#### PUT /accounts/:id
- Require Authentication: `True`
- Authorization: User must be the owner of account 
- Request:
    - Note: Add as much information the request as possible. All `PUT` routes aim to be idempotent, meaning we will do our best to provide a consistent response for the same request every time.
        - the only things you can't change are:
            - `id`
            - `createdAt`
            - `updatedAt`
    
    - Body:
    ```json
    {
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@email.com",
        "username": "johndoe",
        "nickname": "johnny | null",
        "birthdate": "1990-01-01",
        "profession": "Software Engineer | null",
        "skillLevel": "Intermediate | null",
        "avatar": "https://example.com/avatar.jpg | null",
        "bio": "I love coding | null",
        "githubUrl": "https://github.com/johndoe | null"
    }
        
    ```
- Response:
    - Status: `200 OK`
    - Body:
        ```json
            {
                "id": "cuid()",
                "firstName": "John",
                "lastName": "Doe",
                "email": "john.doe@email.com",
                "username": "johndoe",
                "nickname": "johnny | null",
                "birthdate": "1990-01-01",
                "profession": "Software Engineer | null",
                "skillLevel": "Intermediate | null",
                "avatar": "https://example.com/avatar.jpg | null",
                "bio": "I love coding | null",
                "githubUrl": "https://github.com/johndoe | null",
                "createdAt": "2025-02-20T14:30:00.000Z",
                "updatedAt": "2025-02-20T14:30:00.000Z"
            }
        ```

### Delete User Account
#### DELETE /accounts/:id
- Require Authentication: `True`
- Authorization: User must be the owner of account 
- Request:
    - Body: None
- Response:
    - Status: `200 OK`
    - Body:
        ```json
        {
            "message": "User deleted successfully"
        }
        ```
## Projects Endpoints

### Create Project
#### POST /projects
- **Require Auth**: `True` (uses `requireAuth` middleware)
- **Request**:
  - **Body** (JSON):
    ```json
    {
      "title": "required string",
      "description": "required string",
      "githubUrl": "required string",
      "isPublic": "optional boolean",
      "thumbnailUrl": "optional string"
    }
    ```
- **Response**:
  - **Success**:
    - **Status**: 201 Created
    - **Body**: Returns the newly created project object. For example:
      ```json
      {
        "id": "generated_id",
        "title": "Project Title",
        "description": "Project description",
        "githubUrl": "https://github.com/example/project",
        "isPublic": true,
        "thumbnailUrl": "https://example.com/thumbnail.jpg",
        "createdAt": "2025-02-20T14:30:00.000Z",
        "updatedAt": "2025-02-20T14:30:00.000Z"
      }
      ```
  - **Error: Validation Error**:
    - **Status**: 400 Bad Request
    - **Body**:
      ```json
      {
        "error": "Validation error details from zod"
      }
      ```

---

### Get All Projects
#### GET /projects
- **Require Auth**: `False`
- **Request**:
  - No body required.
- **Response**:
  - **Success**:
    - **Status**: 200 OK
    - **Body**: Returns an array of project objects. For example:
      ```json
      [
        {
          "id": "generated_id",
          "title": "Project Title",
          "description": "Project description",
          "githubUrl": "https://github.com/example/project",
          "isPublic": true,
          "thumbnailUrl": "https://example.com/thumbnail.jpg",
          "createdAt": "2025-02-20T14:30:00.000Z",
          "updatedAt": "2025-02-20T14:30:00.000Z"
        }
      ]
      ```
  - **Error**:
    - **Status**: 500 Internal Server Error
    - **Body**:
      ```json
      {
        "error": "Error details"
      }
      ```

---

### Get Project by ID
#### GET /projects/:id
- **Require Auth**: `False`
- **Request**:
  - **Parameters**: 
    - `id` — The ID of the project.
- **Response**:
  - **Success**:
    - **Status**: 200 OK
    - **Body**: Returns the project object with the given ID. For example:
      ```json
      {
        "id": "generated_id",
        "title": "Project Title",
        "description": "Project description",
        "githubUrl": "https://github.com/example/project",
        "isPublic": true,
        "thumbnailUrl": "https://example.com/thumbnail.jpg",
        "createdAt": "2025-02-20T14:30:00.000Z",
        "updatedAt": "2025-02-20T14:30:00.000Z"
      }
      ```
  - **Error: Not Found**:
    - **Status**: 404 Not Found
    - **Body**:
      ```json
      {
        "error": "Project not found"
      }
      ```

---

### Update Project
#### PUT /projects/:id
- **Require Auth**: `True` (uses `requireAuth` middleware)
- **Request**:
  - **Parameters**:
    - `id` — The ID of the project to update.
  - **Body** (JSON): Same structure as **Create Project**:
    ```json
    {
      "title": "required string",
      "description": "required string",
      "githubUrl": "required string",
      "isPublic": "optional boolean",
      "thumbnailUrl": "optional string"
    }
    ```
- **Response**:
  - **Success**:
    - **Status**: 200 OK
    - **Body**: Returns the updated project object. For example:
      ```json
      {
        "id": "generated_id",
        "title": "Updated Project Title",
        "description": "Updated project description",
        "githubUrl": "https://github.com/example/project",
        "isPublic": false,
        "thumbnailUrl": "https://example.com/new-thumbnail.jpg",
        "createdAt": "2025-02-20T14:30:00.000Z",
        "updatedAt": "2025-03-01T12:00:00.000Z"
      }
      ```
  - **Error: Validation Error or Not Found**:
    - **Status**: 400 Bad Request or 404 Not Found
    - **Body**:
      ```json
      {
        "error": "Validation error details or 'Project not found'"
      }
      ```

---

### Delete Project
#### DELETE /projects/:id
- **Require Auth**: `True` (uses `requireAuth` middleware)
- **Request**:
  - **Parameters**:
    - `id` — The ID of the project to delete.
- **Response**:
  - **Success**:
    - **Status**: 200 OK
    - **Body**:
      ```json
      {
        "message": "Project deleted successfully"
      }
      ```
  - **Error: Not Found**:
    - **Status**: 404 Not Found
    - **Body**:
      ```json
      {
        "error": "Project not found"
      }
      ```

---

### Additional Notes

- **Validation**:  
  The endpoints use [Zod](https://github.com/colinhacks/zod) for validating the request body. If the data does not meet the defined schema, an error response will be sent with details about the missing or invalid fields.

- **Database**:  
  All interactions with project data are handled via [Prisma](https://www.prisma.io/), which communicates with your database. In case of any database-related errors, a 500 Internal Server Error might be returned.

- **Error Handling**:  
  The controllers use try-catch blocks and pass errors to a central error-handling middleware, ensuring consistent error responses across all endpoints.
