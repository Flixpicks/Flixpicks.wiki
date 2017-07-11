# User

| Row           | Type   | Description                                   |
|---            |---     |---                                            |
| id            | Int    | Unique movie id                               | 
| name          | String | The User's name                               |
| email         | String | The user's email address                      |
| password      | String | The hashed user password                      |

## Requests

### Get all Users

| Type | Route   |      Description               | 
|---   |---      |---                             |
| Get  | /users | Returns all users in the database | 

Response Example

```
[
    {
        "description": "The Imperial Forces ...",
        "release_date": "1977-05-25T00:00:00.000Z",
        "title": "Star Wars: A New Hope",
        "id": 1,
        "genre": 1,
        "age_rating": 13
    }
]
```

### Get User by ID

| Type | Route       |      Description                        | 
|---   |---          |---                                      |
| Get  | /users/:id | Returns user with the corresponding id | 

Response Example

```
{
    "description": "The Imperial Forces ...",
    "release_date": "1977-05-25T00:00:00.000Z",
    "title": "Star Wars: A New Hope",
    "id": 1,
    "genre": 1,
    "age_rating": 13
}
```

### Add User

| Type  | Route       |      Description                       | 
|---    |---          |---                                     |
| Post  | /register   | Adds new user to the database          | 

See Authentication and Authorization for more details


### Update User

| Type  | Route         |      Description                                      | 
|---    |---            |---                                                    |
| Patch  | /users/:id   | Updates the information of user with corresponding id | 

Body Example (only include fields you want to update)

```
{
    "name": "Luke Skywalker ..",
}
```

### Delete User

| Type    | Route            |      Description                            | 
|---      |---               |---                                          |
| Delete  | /user/:id      | Deletes the user with the corresponding id | 