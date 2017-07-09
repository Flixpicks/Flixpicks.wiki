
# Season

| Row           | Type    | Description                                 |
|---            |---      |---                                          |
| show_id       | Int     | ID of the show the season belongs to        | 
| season_num    | Int     | Season number                               |
| description   | String  | Description of the season (1000 char limit)   |
| release_date  | Date    | Date the season was released on             |

## Requests

### Index

| Type | Route     |      Description                | 
|---   |---        |---                              |
| Get  | /seasons  | Returns all seasons in database | 

Response Example

```
[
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
]
```

### Get by ID

| Type | Route        |      Description                             | 
|---   |---           |---                                           |
| Get  | /seasons/:id | Returns the season with the corresponding id | 

Response Example

```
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
```

### Add Season

| Type  | Route         |      Description                       | 
|---    |---            |---                                     |
| Post  | /seasons      | Adds new season to the database          | 

Body Example

```
{
    "show_id": 2,
    "season_num":2,
    "description": "First Season of The Flash",
    "release_date": "2015-10-14 00:00:00"
}
```

Response Example

```
{
    "description": "First Season of The Flash",
    "release_date": "2014-10-07T00:00:00.000Z",
    "show_id": 2,
    "season_num": 1,
    "id": 1,
    "episodes": []
}
```

### Update Season

| Type  | Route              |      Description                       | 
|---    |---                 |---                                     |
| Patch  | /seasons/:id      | Updates season information based on id | 

Body Example (only include the fields you want to update)

```
{
    "description": "Second season of The Flash"
}
```

Response Example


### Delete Season

| Type    | Route             |      Description                             | 
|---      |---                |---                                           |
| Delete  | /seasons/:id      | Deletes the season with the corresponding id | 

Response Example

### Clear Seasons

| Type    | Route    |      Description                     | 
|---      |---       |---                                   |
| Delete  | /seasons  | Deletes all seasons in the database | 

Response Example