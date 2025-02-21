# API Routes

**_All Syncra API routes are prepended with `/api/{currentAPIVersion}` (Example: /api/v1/projects/:projectId)_**

### Current API Version
- `v1`: Initial API Design

### Nonexistent Routes
Routes that are not listed or routes with the incorrect request method will return a 404 error as such:

```json
{
    "title": "Not Found",
    "message": "The requested resource could not be found.",
    "status": 404,
    "stack": "Stack trace error if in development mode"
}
```

### User Authentication
Endpoints that require a current user to be logged in.

- **Request**: Endpoints that require authentication
- **Error Response**:
    - Status Code: 401 Unauthorized
    - Headers:
        - Content-Type: application/json
    - Body:
        ```json
        {
            "message": "This route requires authentication",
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
        "error": "Forbidden"
    }
    ```

## Accounts Endpoints
### Create Account / Signup
#### POST /accounts/signup
- Require Auth: `False`
- Request:
    - Body:
        ```json
        "firstName": "required",
        "lastName": "required",
        "nickname": "optional",
        "username": "required",
        "email": "required",
        "password": "required",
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
                "message": "Missing or invalid parameters"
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
#### POST /accounts/login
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
#### DELETE /accounts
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