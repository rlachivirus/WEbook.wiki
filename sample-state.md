```javascript
{
  entities: {
    users: {
      1: {
         id: 1,
         firstName: 'Peter',
         lastName: 'Park',
         email: 'ppark@email.com',
         bio: 'Loving life',
         gender: 'Male',
         birthday: 'August 10, 2001',
         profileImg: '.jpg',
         postIds: [],
         commentIds: [],
         friendIds: []
      },
      2: {
         id: 2,
         firstName: 'Tony',
         lastName: 'Shark',
         email: 'tshark@email.com',
         bio: 'A tech guru',
         gender: 'Male',
         birthday: 'May 29, 1970',
         profileImg: '.jpg',
         postIds: [],
         commentIds: [],
         friendIds: []
      },
      3: {
         id: 3,
         firstName: 'Carol',
         lastName: 'Denver',
         email: 'carold@email.com',
         bio: 'Love the space and stars',
         gender: 'Female',
         birthday: 'October 21, 1989',
         profileImg: 'jpg',
         postIds: [],
         commentIds: [],
         friendIds: []
      }
    },
    posts: {
      1: {
         id: 1,
         body: 'Hey, how's the space these days?',
         userId: 1,
         commentIds: [],
         likeIds: []
      },
      2: {
         id: 2,
         body: 'Wish me luck with this iron suit!',
         userId: 2,
         commentIds: [],
         likeIds: []
      },
      3: {
         id: 3,
         body: 'Can't wait to travel again!',
         userId: 3,
         commentIds: [],
         likeIds: []
      }
    },
    comments: {
      1: {
         id: 1,
         body: 'Lovely as always!',
         userId: 3,
         postId: 1,
         commentIds: [],
         likeIds: []
      },
      2: {
         id: 2,
         body: 'That's sick Tony!',
         userId: 1,
         postId: 2,
         commentIds: [],
         likeIds: []
      },
      3: {
         id: 3,
         body: 'Thanks kid!',
         userId: 2,
         postId: 2,
         commentIds: [],
         likeIds: []
      }
    },
    likes: {
      1: {
         id:
         userId:
      },
      2: {
         id:
         userId:
      },
      3: {
         id:
         userId:
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password, please try again"]
  },
  session: { currentUserId: 1 }
}
```