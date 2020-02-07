# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "cindy@abc.com",
        full_name: "Cindy Loop",
        photoUrl: "https://pixabay.com/photos/chicken-hen-free-running-animal-3727097/",
        teamIds: [11, 12], 
        projectIds: [1], 
   
      },
      2: {
        id: 2,
        username: "steve@abc.com",
        full_name: "Steve Loop",
        photoUrl: null,
        teamIds: [12, 13],
        projectIds: [1, 2], 
      },
      3: {
        id: 3,
        username: "luna",
        full_name: "Luna Peter",
        photoUrl: "https://pixabay.com/photos/chicken-hen-free-running-animal-3727097/",
        teamIds: [13],
        projectIds: [], 
      }
    },
    teams: {
      11: {
        id: 11,
        name: "Fundraiser Committee",
        description: "seeking for potential investors capital",
        memberIds: [1],  
        projectIds: [], 
      },
      12: {
        id: 12,
        name: "Marketing",
        description: "",
        memberIds: [1, 2],
        projectIds: [2], 
      },
      13: {
        id: 13,
        name: "Automation Testing Outsourcing",
        description: "",
        memberIds: [2, 3],
        projectIds: [1], 
      }
    },
    projects: {
      1: {
        id: 1,
        name: "Automation Repo Tool",
        description: "review, present and schedule demo deploy",
        taskIds: 2,
        teamId: 13
      },
      2: {
        id: 2,
        name: "SEO experience with Analytics",
        description: "run analytics under Google estimate active users and end to end",
        taskIds: 4,
        teamId: 12,
      }
    },
    tasks: {
      2: {
        id: 2,
        projectId: 1,
        assignee_id: 2,
        author_id: 2,
        title: "Review scripts before deploy",
        due_on: "02/03/2020",
        description: "",
      },
      4: {
        id: 4,
        projectId: 1,
        assignee_id: 1,
        author_id: 2,   
        title: "Update for Google Analytics proposal premium",
        due_on: "02/09/2020",
        description: "to schedule and present with budget proposal",
      },
    }
  },
  ui: {
    loading: true/false
    modal: "login"/"signup",
    navHeader: "Project name"/"Dashboard"/...,
  },
  errors: {
    session: "The combination of credentials is not correct"
  },
  session: { currentUserId: 1 }
}
```