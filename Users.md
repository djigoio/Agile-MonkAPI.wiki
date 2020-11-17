To do any of the following actions, user must authenticate by login first and using the Bearer token received in the login request. Also, the authenticated user MUST be an administrator.

User attributes:
* id: `integer` unique
* email: `string` email of the user
* password: `string` password of the user
* is_admin: `bool` Sets the user to admin, default is false.
* plus Rails standard TIMESTAMP

# Endpoints
## GET /v1/users
- Returns every user in the system
## GET /v1/users/:id
- Returns a specific user in the system
## POST /v1/users
 - Creates a new user
 - Allowed params: `:email`, `:password`, `:is_admin`
## PUT /v1/users/:id
- Updates a user
- Allowed params: `:email`, `:password`, `:is_admin`
## DELETE /v1/users/:id
- Deletes an specific user

# Example of a request
## PUT /v1/users/10
Headers:
 - Authorization: Bearer example_token

Body:
`{
    "email":"Antonio@email.com"
}`

User with ID 10 will have now the email written in the body.