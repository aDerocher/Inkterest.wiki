| Column Name     | Data Type    | Details           |
|-----------------|--------------|-------------------|
| ID              | Int          | Not Null, Primary |
| username        | String(16)   | Not Null          |
| profile-picture | String(2000) | Not Null          |
| email           | String(255)  | Not Null          |
| name            | String(50)   | Not Null          |
| password        | String       | Not Null          |
| created_at       | Date         | Not Null          |
|                 |              |                   |
|                 |              |                   |


| Column Name     | Data Type    | Details                         |
|-----------------|--------------|---------------------------------|
| ID              | Int          | Not Null, Primary               |
| follower        | Int          | Not Null, (fk:references Users) |
| followed_user   | Int          | Not Null, (fk:references Users) |
| created_at      | Date         | Not Null                        |
|                 |              |                                 |
