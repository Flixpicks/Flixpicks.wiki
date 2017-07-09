# Episode

var season_id: Int
    var episode_num: Int
    var title: String
    var description: String
    var release_date: Date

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

### Get by ID

| Type | Route          |      Description                               | 
|---   |---             |---                                             |
| Get  | /episodes/:id  | Returns the episode with the corresponding id  | 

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

### Delete Episode

| Type    | Route              |      Description                              | 
|---      |---                 |---                                            |
| Delete  | /episodes/:id      | Deletes the episode with the corresponding id | 

### Clear Seasons

| Type    | Route      |      Description                     | 
|---      |---         |---                                   |
| Delete  | /episodes  | Deletes all episodes in the database | 
