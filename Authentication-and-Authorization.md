# Authentication and Authorization
While authentication and authorization heavily use the User model object these routes are unique and should be considered outside of the model object itself. This app uses basic email and password authentication and uses persistent session ids for authorization.

## Routes
The two routes below are how to authenticate and authorize a user.

### Creating a user using /register

| Type | Route   |      Description               | 
|---   |---      |---                             |
| Post  | /register | Creates a new user and adds them to the database | 

``` json
{
    "name": "Test User",
    "email": "tester@gmail.com",
    "password": "test"
}
```
### Authenticating using /login

| Type | Route   |      Description               | 
|---   |---      |---                             |
| Post  | /login | Authenticates that a new user exists and sets cookies with session id | 

| Header |  Content  |      Description               | 
|---   |---      |---                             |
| Authentication  | Basic email:password | Passes data to authenticate the user | 

**Note** The `email:password` section of the header needs to be base-64 encoded

After a user has been logged in and the cookies set the user is authorized until the session end by closing the browser or the server. No more headers need to be sent or any extra data sent to the server.
