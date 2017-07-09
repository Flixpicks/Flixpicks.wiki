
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
| Get  | /shows  | Returns all shows in database  | 

Response Example

```
[
    {
        "release_date": "2014-10-14T00:00:00.000Z",
        "seasons": [
            {
                "description": "First Season of The Flash",
                "release_date": "2014-10-07T00:00:00.000Z",
                "show_id": 2,
                "season_num": 1,
                "id": 1,
                "episodes": [
                    {
                        "description": "Orphaned by tragedy and raised by his best friend's father, brilliant CSI Barry Allen gains...",
                        "release_date": "2014-10-07T00:00:00.000Z",
                        "season_id": 1,
                        "episode_num": 1,
                        "id": 1,
                        "title": "Pilot"
                    }
                ]
            }
        ],
        "id": 2,
        "genre": 1,
        "description": "Test.",
        "title": "The Flash",
        "age_rating": 13
    }
]
```

### Get by ID

| Type | Route       |      Description                        | 
|---   |---          |---                                      |
| Get  | /shows/:id  | Returns show with the corresponding id | 

Response Example

```
{
    "release_date": "2014-10-14T00:00:00.000Z",
    "seasons": [
        {
            "description": "First Season of The Flash",
            "release_date": "2014-10-07T00:00:00.000Z",
            "show_id": 2,
            "season_num": 1,
            "id": 1,
            "episodes": [
                {
                    "description": "Orphaned by tragedy and raised by his best friend's father, brilliant CSI Barry Allen gains...",
                    "release_date": "2014-10-07T00:00:00.000Z",
                    "season_id": 1,
                    "episode_num": 1,
                    "id": 1,
                    "title": "Pilot"
                }
            ]
        }
    ],
    "id": 2,
    "genre": 1,
    "description": "Test.",
    "title": "The Flash",
    "age_rating": 13
}
```

### Add Show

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

Response Example

```
{
    "release_date": "2014-10-14T00:00:00.000Z",
    "seasons": [],
    "id": 1,
    "genre": 1,
    "description": "Barry Allen is the...",
    "title": "The Flash",
    "age_rating": 13
}
```

### Update Show

| Type   | Route       |      Description                       | 
|---     |---          |---                                     |
| Patch  | /shows/:id  | Update the fields of a show         | 

Body Example (only include fields that you want to update)

```
{
    "description": "Central City...",
}
```

Response Example

### Delete Show

| Type    | Route            |      Description                            | 
|---      |---               |---                                          |
| Delete  | /shows/:id      | Deletes the show with the corresponding id | 

Response Example

### Clear Shows

| Type    | Route    |      Description                   | 
|---      |---       |---                                 |
| Delete  | /shows  | Deletes all shows in the database | 

Response Example