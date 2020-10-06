## user

| **column name  | data type | details   **              |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| email          | string    | not null, indexed, unique |
| first_name     | string    | not null                  |
| last_name      | string    | not null                  |
| password_diges | string    | not null                  |
| session_token  | string    | not null, indexed, unique |
| city           | string    | not null                  |

## event

| **column name   | data type | details **                |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| date            | date      | not null, indexed, unique |
| time            | datetime  | not null                  |
| title           | string    | not null                  |
| venue           | string    | not null                  |
| address         | string    | not null                  |
| capacity        | integer   | not null                  |
| price           | integer   | not null                  |
| age_restriction | boolean   | not null                  |
| ticket_link     | string    | not null                  |
| genre           | string    | not null                  |

## genre

|**column name| data type | details**             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre       | text      | not null              |

## event_genre 
* joins genre and event

|**column name| data type | details**             |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| genre_id    | integer   | not null, foreign key |
| event_id    | integer   | not null, foreign key |


## ticket 
* joins user & ticket

|**column name| data type | details**                      |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| date        | date      | not null                       |
| venue       | string    | not null                       |
| user_id     | string    | not null, indexed, foreign_key |
| event_id    | string    | not null, indexed, foreign_key |
| quantity    | integer   | not null                       |


