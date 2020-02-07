- Frontend Routes and Components

The presentational components are organized as follows:

* Root
 * App
   * SideBar
   * Main (component wraps render other components as Projects and Members)

The following routes, defined in App, will render components between SideBar and Main.

1. `/` Index
1. `/login` SessionForm
1. `/signup` SessionForm
1. `/:teams` TeamsList for the user
1. `/teams/:teamId` ProjectsList and MembersList for a user team
1. `projects/:projectId` ProjectShow, ProjectListComponent
1. `/:projectId/tasks` TaskIndex, TaskIndexItem
1. `/:projectId/:taskId` TaskShow
