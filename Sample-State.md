```javascript
{
  entities: {
    tasks: {
      user_id: 1,
      title: 'Make my fullstack project',
      description: 'Holy crap I need to hurry up and do this',
      due_date: '2/01/18',
      completed: false
    },
    teams: {
      team_id: 21342,
      teammates: [1,54,2,6]
    }
    project: {
      team_id: 21342,
      tasks: []
    }
  },
  ui: {
    loading: true/false
  }
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    currentUser: {
      id: 1,
      name: 'Justin Rosenstein'
    }
  },
}
```