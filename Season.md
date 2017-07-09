
# Season
var show_id: Int
    var season_num: Int
    var description: String
    var release_date: Date

| Row           | Type    | Description                                 |
|---            |---      |---                                          |
| show_id       | Int     | ID of the show the season belongs to        | 
| season_num    | Int     | Season number                               |
| description   | String  | Description of the show (1000 char limit)   |
| release_date  | Date    | Date the season was released on             |

## Requests

### Index

| Type | Route     |      Description                | 
|---   |---        |---                              |
| Get  | /seasons  | Returns all seasons in database | 

### Get by ID

| Type | Route        |      Description                             | 
|---   |---           |---                                           |
| Get  | /season/:id  | Returns the season with the corresponding id | 

### Add Season

| Type  | Route         |      Description                       | 
|---    |---            |---                                     |
| Post  | /seasons      | Adds new season to the database          | 

Body Example

```
{
    "showID": 1,
    "seasonNum":2,
    "description": "Second season of The Flash",
    "releaseDate": "2015-10-14 00:00:00"
}
```

### Delete Season

| Type    | Route             |      Description                            | 
|---      |---                |---                                          |
| Delete  | /seasons/:id      | Deletes the season with the corresponding id | 

### Clear Seasons

| Type    | Route    |      Description                   | 
|---      |---       |---                                 |
| Delete  | /shows  | Deletes all seasons in the database | 
