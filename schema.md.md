# Schema

### `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |        
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `full_name`       | string    | not null                  |
| `photo_url`       | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
### `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | text      |                                |
| `due_on`             | datetime  |                                |
| `completed`          | boolean   |                                |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `team_id`            | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `owner_id` 
  
### `tasks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |
| `description`     | text      |                                |
| `project_id`      | integer   |  indexed, foreign key          |
| `assignee_id`     | integer   |  indexed, foreign key          | 
| `due_on`          | datetime  |                                |
| `completed`       | boolean   |                                | 
| `parent_id`       | integer   |                                |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `assignee_id` references `users`  
+ `project_id` references `projects`
+ `parent_id` references `tasks`
+ index on `[:project_id, :assignee_id]`

### `teams`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null, indexed              |
| `description`     | text      |                                |   
| `responsible_id`  | integer   | indexed, foreign key           |   

+ index on `name`
+ `responsible_id` references `users` 


### `team_members`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `member_id`       | integer   | not null, indexed, foreign key |
| `team_id`         | integer   | not null, indexed, foreign key |

+ `member_id` references `users`  
+ `team_id` references `teams`
+ index on `[:team_id, :user_id]`





	

	

