
# Show

| Row           | Type   | Description                                   |
|---            |---     |---                                            |
| title         | String | Title of the show                             | 
| description   | String  | Description of the show (1000 char limit)    |
| release_date  | Date   | Date the show was released                    |
|  age_rating   | Int    | Enum value that corresponds to an age rating  | 
|  genre        | Int    | Enum value that corresponds to a genre        | 

## Requests

### Index

| Type | Route   |      Description               | 
|---   |---      |---                             |
| Get  | /shows  | Returns all shows in database | 

### Get by ID

| Type | Route       |      Description                        | 
|---   |---          |---                                      |
| Get  | /shows/:id  | Returns show with the corresponding id | 

### Add Movie

| Type  | Route       |      Description                       | 
|---    |---          |---                                     |
| Post  | /shows      | Adds new show to the database          | 

Body Example

```
{
    "title": "The Flash",
    "description": "Barry Allen is the...",
    "release_date": "2014-10-14 00:00:00",
    "age_rating": 2,
    "genre": 1
}
```

### Delete Show

| Type    | Route            |      Description                            | 
|---      |---               |---                                          |
| Delete  | /shows/:id      | Deletes the show with the corresponding id | 

### Clear Shows

| Type    | Route    |      Description                   | 
|---      |---       |---                                 |
| Delete  | /shows  | Deletes all shows in the database | 
