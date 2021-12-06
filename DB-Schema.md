## Users
| Column name    | Data Type     | Details               |
|----------------|---------------|-----------------------|
| id             | int           | not null, primary key |
| username       | sting         | not null, unique      |
| email          | string        | not null, unique      |
| hashedPassword | string.binary | not null              |


## Spells 

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| title       | string    | not null              |
| content     | text      |                       |
| grimoireId  | int       | not null, foreign key |        

* `userId references users table`
* `grimoireId references grimoires table`

## Grimoires 

| Column name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| name        | string    | not null              |

* `userId references users table`

