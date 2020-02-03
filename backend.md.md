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

### **`teams`** 

`GET /api/teams` - returns relevant teams (filtered by user access)

`GET /api/teams/:id` - returns team

`POST /api/teams` - creates a team

`PATCH /api/teams/:id` - edit a team

`DELETE /api/teams/:id` - remove a team

### **`projects`** 

`GET /api/teams/:id/projects` - returns project (filtered by user teams)

`GET /api/teams/:id/projects/:id` - returns project

`POST /api/teams/:id/projects` - creates a project

`PATCH /api/teams/:id/projects/:id` - edit a project

`DELETE /api/teams/:id/projects/:id` - remove a project

### **`members`** 

`GET /api/teams/:id/members` - returns team members 

`GET /api/teams/:id/members/:id` - returns a team member

`POST /api/teams/:id/members` - adds a team member

`DELETE /api/teams/:id/members/:id` - remove a team member

### **`tasks`** 

`GET /api/teams/:id/projects/:id/columns/:id/tasks` - returns tasks (filtered by user category )

`GET /api/teams/:id/projects/:id/columns/:id/task/:id` - returns task

`POST /api/teams/:id/projects/:id/columns/:id/task` - creates a task

`PATCH /api/teams/:id/projects/:id/columns/:id/tasks/:id` - edit a task

`DELETE /api/teams/:id/projects/:id/columns/:id/tasks/:id` - remove a task


### **`comments`** 

`GET /api/teams/:id/projects/:id/columns/:id/tasks/:id/comments` - returns comments task related

`POST /api/teams/:id/projects/:id/columns/:id/tasks/:id/comment` - creates a comment

`PATCH /api/teams/:id/projects/:id/columns/:id/tasks/:id/comments/:id` - edit a comment

`DELETE /api/teams/:id/projects/:id/columns/:id/tasks/:id/comments/:id` - remove a comment