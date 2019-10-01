```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'johndoe',
        email: 'johndoe1988@email.io',
      },
      2: {
        id: 2,
        username: 'jdoe',
        email: 'janedoe1988@email.io',
      },
      3: {
        id: 3,
        username: '',
        email: '',
        password_digest: '',
        session_token: '',
      }
    },
    videos: {
      1: {
        id: 1,
        title: '',
        description: '',
        video_link: '',
        user_id: 3,
      },
      2: {
        id: 2,
        title: '',
        description: '',
        video_link: '',
        user_id: 2,
      },
      3: {
        id: 3,
        title: '',
        description: '',
        video_link: '',
        user_id: 1,
      }
    },
    comments: {
      1: {
        id: 1,
        body: '',
        user_id: 2,
        video_id: 1,
      },
      2: {
        id: 2,
        body: '',
        user_id: 3,
        video_id: 2,
      },
      3: {
        id: 3,
        body: '',
        user_id: 1,
        video_id: 3,
      }
    },
    likes: {
      1: {
        user_id: 3,
        video_id: 2,
      },
      2: {
        user_id: 1,
        video_id: 3,
      },
      3: {
        user_id: 2,
        video_id: 1,
      }
    }
  }
}
```