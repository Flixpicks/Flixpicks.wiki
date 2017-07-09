# Movie

| Row           | Type   | Description                                   |
|---            |---     |---                                            |
| id            | Int    | Unique movie id                               | 
| title         | String | Title of the movie                            | 
| description   | String | Description of the movie (limit 1000 chars)   | 
| release_date  | Date   | Date the movie was released                   |
|  age_rating   | Int    | Enum value that corresponds to an age rating  | 
|  genre        | Int    | Enum value that corresponds to a genre        | 

## Requests

### Index

| Type | Route   |      Description               | 
|---   |---      |---                             |
| Get  | /movies | Returns all movies in database | 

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

### Get by ID

| Type | Route       |      Description                        | 
|---   |---          |---                                      |
| Get  | /movies/:id | Returns movie with the corresponding id | 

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

### Add Movie

| Type  | Route       |      Description                       | 
|---    |---          |---                                     |
| Post  | /movies    | Adds new movie to the database          | 

Body Example

```
{
    "title": "Star Wars: A New Hope",
    "description": "The Imperial Forces ..",
    "release_date": "1977-05-25 00:00:00",
    "age_rating": 13,
    "genre": 1
}
```

Response Example

```
{
    "title": "Star Wars: A New Hope",
    "description": "The Imperial Forces ..",
    "release_date": "1977-05-25T00:00:00.000Z",
    "age_rating": 13,
    "genre": 1,
    "id": 1
}
```

### Update Movie

| Type  | Route         |      Description                                      | 
|---    |---            |---                                                    |
| Post  | /movies/:id   | Updates the information of move with corresponding id | 

Body Example (only include fields you want to update)

```
{
    "description": "Luke Skywalker ..",
}
```

Response Example

### Delete Movie

| Type    | Route            |      Description                            | 
|---      |---               |---                                          |
| Delete  | /movies/:id      | Deletes the movie with the corresponding id | 

Response Example

### Clear Movies

| Type    | Route    |      Description                   | 
|---      |---       |---                                 |
| Delete  | /movies  | Deletes all movies in the database | 

Response Example