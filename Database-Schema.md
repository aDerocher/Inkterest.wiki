| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| username        | String(16)   | Not Null          |
| profile-picture | String(2000) | Not Null          |
| email           | String(255)  | Not Null          |
| name            | String(50)   | Not Null          |
| password        | String       | Not Null          |
| created_at      | Date         | Not Null          |
|                 |              |                   |
|                 |              |                   |


| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| ID              | Int          | Not Null, Primary               |
| follower        | Int          | Not Null, (fk:references Users) |
| followed_user   | Int          | Not Null, (fk:references Users) |
| created_at      | Date         | Not Null                        |
|                 |              |                                 |


| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| Id              | Int          | Not Null, Primary               |
| creator         | Int          | Not Null, (fk:references Users) |
| image           | string(2000) | Not Null                        |
| title           | string(100)  | Not Null,                       |
| subtitle        | string(500)  |                                 |
| destination_link| string(2000) |                                 |
| created_at      | Date         | Not Null                        |
| updated_at      | Date         | Not Null                        |


| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| Id              | Int          | Not Null, Primary               |
| board_name         | Int          | Not Null, (fk:references Users) |
| owner           | string(2000) | Not Null                        |
| pins           | string(100)  | Not Null,                       |
| subtitle        | string(500)  |                                 |
| destination_link| string(2000) |                                 |
| created_at      | Date         | Not Null                        |
| updated_at      | Date         | Not Null                        |