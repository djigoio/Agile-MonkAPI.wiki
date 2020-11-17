To access the customer endpoints, we first have to authenticate ourselves by adding the Authorization header with our user token.

Customer attributes:
id: _integer _unique
name: _string _name of the customer
surname: _string _surname of the customer
created_by _string _id of the user that created the customer (IN PROGRESS)
updated_by _string _id of the user that updated the customer the last (IN PROGRESS)
avatar file _avatar _file of the customer. A default is set in case no avatar is provided when creating a new record

plus Rails standard TIMESTAMP.