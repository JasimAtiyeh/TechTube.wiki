```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "johndoe",
        email: "johndoe1988@email.io",
        channel_name: "ghost hunters",
        comments: [43, 12, 5],
        liked_videos: [4, 18],
        liked_comments: [4, 18],
      },
      2: {
        id: 2,
        username: "jdoe",
        email: "janedoe1988@email.io",
        channel_name: "poltergeist",
        comments: [43, 12, 5],
        liked_videos: [6],
        liked_comments: [4, 18],
      },
      3: {
        id: 3,
        username: "sarah12",
        email: "sarah@email.com",
        channel_name: "casper",
        comments: [43, 12, 5],
        liked_videos: [56, 21, 8],
        liked_comments: [4, 18],
      }
    },
    videos: {
      1: {
        id: 1,
        title: "The Most Unsatisfying Video in the World ever made",
        description: "The Most Unsatisfying Video in the World ever made",
        channel_name: "casper",
        video_url: https://www.youtube.com/watch?v=adcAbAJtElc,
        thunmbnail_link: video.thumbnail,
        comments: [3, 34, 12]
      },
      2: {
        id: 2,
        title: "Top 10 Stars Who Were Booed at Award Shows",
        description: "Top 10 Stars Who Were Booed at Award Shows",
        channel_name: "poltergeist",
        video_url: https://www.youtube.com/watch?v=adcAbAJtElc,
        thunmbnail_link: video.thumbnail,
        comments: [3, 34, 12]
      },
      3: {
        id: 3,
        title: "Worst Music Video Ever",
        description: "so bad it's.......good ? ",
        channel_name: "ghost hunters",
        video_url: https://www.youtube.com/watch?v=adcAbAJtElc,
        thunmbnail_link: video.thumbnail,
        comments: [3, 34, 12]
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Worst video I've ever seen!",
      },
      2: {
        id: 2,
        body: "Awful! This person should be banned!",
      },
      3: {
        id: 3,
        body: "My ears hurt 👎",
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