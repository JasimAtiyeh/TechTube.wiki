```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'johndoe',
        email: 'johndoe1988@email.io',
        uploaded_videos: [5, 23, 17]
        liked_videos: [4, 18]
      },
      2: {
        id: 2,
        username: 'jdoe',
        email: 'janedoe1988@email.io',
        uploaded_videos: [5, 23, 17]
        liked_videos: [6]
      },
      3: {
        id: 3,
        username: 'sarah12',
        email: 'sarah@email.com',
        uploaded_videos: [5, 23, 17]
        liked_videos: [56, 21, 8]
      }
    },
    videos: {
      1: {
        id: 1,
        title: 'The Most Unsatisfying Video in the World ever made',
        description: 'The Most Unsatisfying Video in the World ever made',
        video_link: 'https://www.youtube.com/watch?v=16v2eojZ_l8',
        user_id: 3,
      },
      2: {
        id: 2,
        title: 'Top 10 Stars Who Were Booed at Award Shows',
        description: 'Top 10 Stars Who Were Booed at Award Shows',
        video_link: 'https://www.youtube.com/watch?v=IhnI1geDce0',
        user_id: 2,
      },
      3: {
        id: 3,
        title: 'Worst Music Video Ever',
        description: 'so bad it/'s.......good ? ',
        video_link : 'https://www.youtube.com/watch?v=6EqxOvMIYMU',
        user_id: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        body: 'Worst video I/'ve ever seen!',
        user_id: 2,
        video_id: 1,
      },
      2: {
        id: 2,
        body: 'Aweful! This person should be banned!',
        user_id: 3,
        video_id: 2,
      },
      3: {
        id: 3,
        body: 'My ears hurt 👎',
        user_id: 1,
        video_id: 3,
      }
    }
  },
  ui: {
    loading: true / false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videoUpload: ["Video title cannot be blank"],
    videoComment: ["Comment Body cannot be blank"]
  },
  session: {
    currentUserId: 25
  }
}
```