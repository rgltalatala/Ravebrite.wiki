# Database Schema

## Name

| Column Name     | Data Type | Details                   |
|-|-|-|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Event

| Column Name | Data Type | Details                        |
|-|-|-|
| id          | integer   | not null, primary key          |
| host_id     | integer   | not null, indexed, foreign key |
| title       | string    | not null                       |
| description | string    | not null                       |
| location    | string    | not null                       |
| start_date  | date      | not null                       |
| end_date    | date      | not null                       |
| start_time  | time      | not null                       |
| end_time    | time      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Registration/Tickets

| Column Name | Data Type | Details                        |
|-|-|-|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| event_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Bookmarks

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| event_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |