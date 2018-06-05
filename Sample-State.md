```javascript
{
  entities: {
    photos: {
      24: {
        id: 24,
        title: "night sky",
        userId: 12,
        albumId: 6
      },
      17: {
        id: 17,
        title: "bridges",
        userId: 5,
        albumId: 3
      }
    }
    users: {
      5: {
        id: 5,
        username: "coolguy4",
      },
      12: {
        id: 12,
        username: "coolgirl2",
      }
    }
    albums: {
      3: {
        id: 3,
        title: "architecture",
        userId: 5
      },
      6: {
        id: 6,
        title: "scenery",
        userId: 12
      }
    }
    comments: {
      9: {
        id: 9,
        body: "pretty picture",
        userId: 5,
        photoId: 24
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { id: 57 }
}
