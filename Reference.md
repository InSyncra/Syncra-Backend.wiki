## Overview
Welcome to the Backend Developer Reference! This page is your go-to resource for understanding the core functions, utilities, and middleware available to you while building and extending our backend.

This reference is not a tutorial—it's a quick-access guide to what you can use. It’s designed to help you:

🔍 Discover reusable functions (e.g. auth, validation, file handling)

🧰 Understand available middleware and how to apply them

🧪 Reuse common patterns instead of reinventing the wheel

🔐 Respect role-based access and project conventions

📚 Integrate seamlessly with the frontend and third-party services (e.g. Stripe, Prisma)

If you're unsure whether a utility or pattern already exists, check here first.

## ZodSchemas
_src/schemas_

All ZodSchemas have been separated and moved to the schemas folder. For consistency and conventional purposes, please format all ZodSchemas accordingly:

- Name the file as lowercase and singular (i.e. project.js)
- Name the exported schema in PascalCase and export as const
```js
export const CommentSchema = z.object({
	body: z
		.string({ message: "Text is required" })
		.min(1, { message: "Text must be at least 1 character" })
		.max(10000, { message: "Text exceeds 10000 characters" }),
});

```

## Getting a User
Passport uses session-based authentication to store and retrieve info pertaining to the authenticated user. The user gets attached to the request object as `req.user` and the details of the user can be accessed within any route handler. This is synced with the data we hold in our database. 

## Libraries
The Libraries _(src/lib)_ folder holds configurations for third-party services needed to run the app

### Stripe
The stripe object now comes from src/lib/stripe.js. All Stripe functions operate the same

### Prisma
The prisma object now comes from src/lib/prisma.js. All Prisma functions operate the same

**Note: If you are having trouble with prisma:**
1. Make sure all dependencies are installed `pnpm install`
2. Try running `pnpx prisma generate` to update your prisma client
3. Your db may be out of sync. Run `pnpx prisma db push`
4. If all fails, run `pnpx prisma migrate reset` and type `y` when confirming losing data. Do not press Enter.


### PassportJs
The PassportJs config and authentication has already been setup and is not needed to be used as function or any other use.

---

## Utilities/Helper Functions
The Utilities _(src/utils)_ folder is for single-responsibility helper functions that make the coding process easier. 

### sendSuccessResponse(res, {data, status, message})
_src/utils/responses.js_

Utility function to send a standardized and formatted success response. `res` is the Response Object (required), and the following params are added as options

- data (required): the information (any) to return or null
- status (optional): the status code to send back, if not provided, defaults to `200 OK`
- message (optional): the message that gets sent to our server log if needed

```js
/*
	In this case, I can return a success response regardless if the user is authenticated or not
*/
export async function getCurrentUser(req, res, next) {
	try {
		if (!req.user || typeof req.isAuthenticated !== "function" || !req.isAuthenticated()) {
			return sendSuccessResponse(res, { data: null });
		}
		return sendSuccessResponse(res, { data: req.user });
	} catch (error) {
		next(error);
	}
}
```
**Example: making a request to /api/v1/auth/me returns the following:**

```json
{
  "success": true,
  "data": {
    "id": "cmaxac2gl0000ctsfu55ex9re",
    "firstName": "Demo",
    "lastName": "User",
    "nickname": null,
    "username": "demo-user",
    "email": "me@demo.com",
    "birthdate": "12-25-1995",
    "profession": null,
    "skillLevel": null,
    "avatar": null,
    "bio": null,
    "githubUrl": null,
    "pastProjectLinks": [],
    "createdAt": "2025-05-21T01:49:36.500Z",
    "updatedAt": "2025-05-21T01:49:36.500Z"
  },
  "error": null
}
```

### sendErrorResponse(res, {data, status, message})
_src/utils/responses.js_

Utility function to send a standardized and formatted error response. `res` is the Response Object (required), and the following params are added as options

- error (required): the error (any) to return
- status (optional): the status code to send back, if not provided, defaults to `500 Internal Server Error`. However, it is recommended to add a specific error code
- message (optional): the message that gets sent to our server log if needed

Returns
```json
{
	success: false,
	error: "Whatever error occurs at the time"
	data: null
}
```

### logger
_src/utils/logger.js_

Uses the `winston` logger object to format and display information to be logged to the console. The information also gets logged to our

You can pretty much use this like console.log but replace with

- logger.log(message, ...data[])
- logger.info(message, ...data[]) - Non-error messages
- logger.warn(message, ...data[])
- logger.error(message, ...data[])

Refer to the [Winston Documentation](https://github.com/winstonjs/winston?tab=readme-ov-file) for more details


---
## Middlewares
Located in /src/middlewares

### requireAuth
_src/middlewares/auth.js_

Function that requires an authenticated user in order to proceed with the request. Use this on routes that require the user to be logged in as a way to _protect_ certain routes

```js
// create a new project. User must be logged in.
projectRoutes.post("/", requireAuth, createProject);
```

Returns
- If successful, passes request to the next function
- If user is not authenticated, it will return a 401 Unauthorized Error Response
```json
{
	"success": false,
    "data": null,
    "error": "Unauthorized"
}
```

### validate(ZodSchema)
Check if the incoming request body has the valid and appropriate parameters needed before passing the request along. Helpful in preventing missing params needed for Prisma.

Schema passed in must be a valid `ZodSchema`

```js
// create a new project. User must be logged in AND the req.body
// must have required params to create a project
projectRoutes.post("/", requireAuth, validate(ProjectSchema), createProject);
```

Returns
- If meets validation requirements, passes request to the next function
- If not, passes along all validation errors as an array (error.errors) and returns 400 Validation Error

### checkResourceExists(modelName)
Useful for routes where a specific resource is needed _`(e.g. /projects/:id)`_. This middleware checks if the resource exists in the database before moving along.

**For now, it does not pass the resource along. This is to keep all middleware designed for a specific purpose**

This function only accepts the model name in _lowercase_. Accepted model names:
- user
- project
- comment
- subscription

```js
// get project by id
projectRoutes.get("/:id", checkResourceExists("project"), getProjectById);
```

Returns
- If successful, passes along to next function
- If not, returns 404 Data Not Found

### checkResourceOwnership(modelName)
Checks if the owner of the requested resource is the currently logged in user. Useful for routes where sensitive data can only be manipulated by the authorized user(s). In the future, this will be more robust to pass in the owner param (userId, ownerId, creator, etc).

```js
// Update a project details
// Requires login, the project to exist, and that the logged in user
// is the authorized user of the project

projectRoutes.put(
	"/:id",
	requireAuth,
	checkResourceExists("project"),
	checkResourceOwnership("project"),
	updateProjectById,
);
```

## Error Handlers
_src/middlewares/errorHandlers.js_

** All of these middleware functions are not to be used within routes **

### resourceNotFoundError
Returns a 404 if the request is to a route that can not be found. Passes error to error handler

### prismaClientValidationError
Checks if the error passed in is of the PrismaClient Error type. If so, formats error as 400 and passes along to error handler

### errorHandler
Final route in syncra backend to recieve and send out the error. This will usually be errors of the 404 Route Not Found,  400 Validation Error, or 500 Internal Server Error

