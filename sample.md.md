# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "email1@abc.com",
        fullName: "Cindy Loop",
        photoUrl: "",
        teamIds: [1],
      },
      2: {
        id: 2,
        email: "email2@abc.com",
        fullName: "Henry Up",
        photoUrl: "",
        teamIds: [2, 3],
      },
      3: {
        id: 3,
        email: "email3@abc.com",
        fullName: "Luna Stev",
        photoUrl: null,
        teamIds: [1, 3],
      }
    },
    teams: {
      1: {
        id: 1,
        name: "Team1",
        description: "",
        teamMemberIds: [1],
      },
      2: {
        id: 2,
        name: "Team2",
        description: "",
        teamMemberIds: [2],
      },
      3: {
        id: 3,
        name: "Team3",
        description: "",
        teamMemberIds: [2, 3],
      }
    },
    projects: {
      1: {
        id: 1,
        name: "Project1",
        ownerId: 2,    
        teamId: 2,    
      },
      2: {
        id: 2,
        name: "Project2",
        ownerId: 1,
        teamId: 1,
      }
    },
  },
  ui: {
    loading: true/false
    modal: "login"/"signup",
    navHeader: "project email"/"Home"/...,
  },
  errors: {
    session: "The username/password is not correct. Did you forget your username/password?"
  },
  session: { currentUserId: 1 }
}
```