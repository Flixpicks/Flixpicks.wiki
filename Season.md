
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

### Get by ID

| Type | Route        |      Description                             | 
|---   |---           |---                                           |
| Get  | /seasons/:id | Returns the season with the corresponding id | 

### Add Season

| Type  | Route         |      Description                       | 
|---    |---            |---                                     |
| Post  | /seasons      | Adds new season to the database          | 

Body Example

```
{
    "show_id": 1,
    "season_num":2,
    "description": "Second season of The Flash",
    "release_date": "2015-10-14 00:00:00"
}
```

### Delete Season

| Type    | Route             |      Description                            | 
|---      |---                |---                                          |
| Delete  | /seasons/:id      | Deletes the season with the corresponding id | 

### Clear Seasons

| Type    | Route    |      Description                   | 
|---      |---       |---                                 |
| Delete  | /seasons  | Deletes all seasons in the database | 
