To do any of the following actions, user must authenticate by login first and using the Bearer token received in the login request.

Customer  attributes:
* id: _integer _unique
* name: _string _name of the customer
* surname: _string _surname of the customer
* created_by _string _id of the user that created the customer (IN PROGRESS)
* updated_by _string _id of the user that updated the customer the last (IN PROGRESS)
* avatar file _avatar _file of the customer. A default is set in case no avatar is provided when creating a new record
* plus Rails standard TIMESTAMP
# Endpoints
## GET /v1/customers
- Returns every customer in the system
## GET /v1/customers/:id
- Returns a specific customer in the system
## POST /v1/customers
 - Creates a new customer
Allowed params: `:name`, `:surname`, `:avatar`
## PUT /v1/customers/:id
- Updates a customer
Allowed params: `:name`, `:surname`, `:avatar`
## DELETE /v1/customers/:id
- Deletes an specific customer

# Example of a request
## PUT /v1/customers/10
Headers:
 - Authorization: Bearer example_token

Body:
`{
    "name":"Antonio"
}`

User with ID 10 will have now the name of Antonio.