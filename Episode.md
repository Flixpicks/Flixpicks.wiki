# Episode

| Row           | Type      | Description                                  |
|---            |---        |---                                           |
| season_id     | Int       | ID of the season the show belongs to         | 
| episode_num   | Int       | Episode number                               |
| title         | String    | Title of the episode                         |
| description   | String    | Description of the episode (1000 char limit) |
| release_date  | Date      | Date the season was released on              |

## Requests

### Index

| Type | Route      |      Description                 | 
|---   |---         |---                               |
| Get  | /episodes  | Returns all episodes in database | 

Response Example

```
[
    {
        "description": "Orphaned by tragedy and raised by his best friend's father, brilliant CSI Barry Allen gains...",
        "release_date": "2014-10-07T00:00:00.000Z",
        "season_id": 1,
        "episode_num": 1,
        "id": 1,
        "title": "Pilot"
    }
]
```

### Get by ID

| Type | Route          |      Description                               | 
|---   |---             |---                                             |
| Get  | /episodes/:id  | Returns the episode with the corresponding id  | 

Response Example

```
{
    "description": "Orphaned by tragedy and raised by his best friend's father, brilliant CSI Barry Allen gains...",
    "release_date": "2014-10-07T00:00:00.000Z",
    "season_id": 1,
    "episode_num": 1,
    "id": 1,
    "title": "Pilot"
}
```

### Add Episode

| Type  | Route         |      Description                       | 
|---    |---            |---                                     |
| Post  | /episodes      | Adds new episode to the database      | 

Body Example

```
{
    "season_id": 1,
    "episode_num": 1,
    "title":"Pilot",
    "description": "Orphaned by tragedy and raised by his best friend's father, brilliant CSI Barry Allen...",
    "release_date":"2014-10-07 00:00:00"
}
```

Response Example

```
{
    "description": "Orphaned by tragedy and raised by his best friend's father, brilliant CSI Barry Allen...",
    "release_date": "2014-10-07T00:00:00.000Z",
    "season_id": 1,
    "episode_num": 1,
    "id": 1,
    "title": "Pilot"
}
```

### Update Episode

| Type  | Route         |      Description                              | 
|---    |---            |---                                            |
| Patch | /episodes/:id | Updates the episode with the corresponding id | 

Body Example (only include the fields you want to update)

```
{
    "description": "Barry Allen is a CSI..."
}
```

Response Example

### Delete Episode

| Type    | Route              |      Description                              | 
|---      |---                 |---                                            |
| Delete  | /episodes/:id      | Deletes the episode with the corresponding id | 

Response Example

### Clear Episodes

| Type    | Route      |      Description                     | 
|---      |---         |---                                   |
| Delete  | /episodes  | Deletes all episodes in the database | 

Response Example