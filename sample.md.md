# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "test@abc.com",
        fullName: "Cindy Loop",
        photoUrl: "",
        teamIds: [1],
      },
      2: {
        id: 2,
        email: "test1@abc.com",
        fullName: "Louise Stev",
        photoUrl: "",
        teamIds: [2, 3],
      },
    },
    teams: {
      1: {
        id: 1,
        name: "Team1",
        description: "",
        MemberIds: [1],
        ProjectIds: [2,3]
      },
      2: {
        id: 2,
        name: "Team2",
        description: "",
        MemberIds: [2],
        ProjectIds: [1]
      },
      3: {
        id: 3,
        name: "Team3",
        description: "",
        MemberIds: [2, 3],
        ProjectIds: [1],
      }
    },
    projects: {
      1: {
        id: 1,
        name: "Project1",   
        teamId: 2,    
      },
      2: {
        id: 2,
        name: "Project2",
        teamId: 1,
      }
    },
  },
  ui: {
    loading: true/false
    modal: "login"/"signup",
    navHeader: "Project name"/"Dashboard"/...,
  },
  errors: {
    session: "The username/password combination is not correct.?"
  },
  session: { currentUserId: 1 }
}
```