# Schema

### `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `full_name`       | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
### `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `description`        | text      | not null                       |
| `team_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

### `columns` as category
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `project_id`         | integer   | not null                       |


### `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `description`     | text      |                                |
| `author_id`       | integer   |  not null                      |
| `project_id`      | integer   |  indexed, foreign key          |
| `assignee_id`     | integer   |  indexed, foreign key          | 
| `due_on`          | datetime  |                                |
| `completed`       | boolean   |                                | 
| `column_id`       | integer   |                                |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `assignee_id` references `members`  
+ `author_id` references `members` 
+ `project_id` references `projects`
+ `column_id` references `category`


### `teams`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `description`     | text      |                                |   

+ index on `name`



### `memberships`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `member_id`       | integer   | not null, indexed, foreign key |
| `team_id`         | integer   | not null, indexed, foreign key |

+ `member_id` references `users`  
+ `team_id` references `teams`
+ index on `[:team_id, :user_id]`





	

	

