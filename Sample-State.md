### Sample State

``` javascript
{
  entities: {
    lists: {
      1: {
        id: 1,
        title: "Mindfulness",
        user_id: 11,
        meditationIds: [1, 2]
      },
      2: {
        id: 2,
        title: "Letting Go",
        user_id: 25,
        meditationIds: [3, 4, 5]
      },
      3: {
        id: 3,
        title: "Focus",
        user_id: 11,
        meditationIds: [6]
      }
    },

    meditations: {
      4: {
        id: 1,
        meditation_name: "Acceptance",
        category: "happiness",
        duration: 00:05:00
      },
      5: {
        id: 2,
        meditation_name: "Frustration",
        category: "anger",
        duration: 00:10:00
      },
    },

    users: {
      6: {
        id: 1,
        username: "mastermindful",
        email: "masterthismind@gmail.com",
        authoredLists: [1, 3],
        favoritedMeditations: [2],
        timeListened: 00:37:45,
        sessionsCompleted: 14,
        averageDuration: 00:06:30
      },
      7: {
        id: 2,
        username: "be_still",
        email: "mellowmood@yahoo.com",
        authoredLists: [3, 5],
        favoritedMeditations: [2, 6, 3],
        timeListened: 02:35:58,
        sessionsCompleted: 25,
        averageDuration: 00:15:09
        
      },
    }

    favorites: {
      11: {
        id: 11,
        user_id: 2,
        mediation_id: 5,
     
      },
      11: {
        id: 11,
        user_id: 2,
        mediation_id: 7,
        
      },
    }

    friendships: {
      12: {
        id: 1,
        userA_id: 2,
        userB_id: 3
     
      },
      13: {
        id: 2,
        userA_id: 2,
        userB_id: 7,
        
      },
    }
  },
  
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listName: ["List name cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```