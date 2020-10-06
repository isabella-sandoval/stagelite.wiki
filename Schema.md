## User

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| email          | string    | not null, indexed, unique |
| first_name     | string    | not null                  |
| last_name      | string    | not null                  |
| password_diges | string    | not null                  |
| session_token  | string    | not null, indexed, unique |
| city           | string    | not null                  |
