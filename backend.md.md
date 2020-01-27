# Backend routes

## HTML

`GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**

`GET /api/users` - returns the user information (avatar profile) for the User Search feature

`POST /api/users` - sign up


### **`session`**

`POST /api/session` - log in

`DELETE /api/session` - log out

### **`projects`** 

`GET /api/projects` - returns relevant project (filtered by user access)

`GET /api/project/:id` - returns project

`POST /api/project` - creates a project

`PATCH /api/projects/:id` - edit a project

`DELETE /api/projects/:id` - remove a project

### **`tasks`** 

`GET /api/tasks` - returns relevant tasks (filtered by user access)

`GET /api/task/:id` - returns task

`POST /api/task` - creates a task

`PATCH /api/tasks/:id` - edit a task

`DELETE /api/tasks/:id` - remove a task

### **`teams`** 

`GET /api/teams` - returns relevant teams (filtered by user access)

`GET /api/team/:id` - returns team

`POST /api/team` - creates a team

`PATCH /api/team/:id` - edit a team

`DELETE /api/team/:id` - remove a team

### **`members`** 

`GET /api/:teamId/members` - returns team members (filtered by user access)

`GET /api/:teamId/members/:memberId` - returns a team member

`POST /api/:teamId/members` - adds a team member

`DELETE /api/:teamId/members/:memberId` - remove a team member

### **`comments`** 

`GET /api/tasks/:id/comments` - returns comments task related

`POST /api/task/:id/comment` - creates a comment

`PATCH /api/tasks/:id/comments/:id` - edit a comment

`DELETE /api/tasks/:id/comments/:id` - remove a comment