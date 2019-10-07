```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Rae",
        email: "raesakato20@gmail.com",
        joinedServerIds: [1, 2]
      },
      2: {
        id: 2,
        username: "Umi",
        email: "sonodaumi0226@gmail.com",
        joinedServerIds: [1]
      },
      3: {
        id: 3,
        username: "Kisa",
        email: "admiralkisaragi@gmail.com",
        joinedServerIds: [1, 2]
      }
    },
    servers: {
      1: {
        id: 1,
        name: "Creepy Nailbiters",
        admin_id: 3,
        joinedChannelIds: [1, 2]
      },
      2: {
        id: 2,
        name: "dmKisaRae",
        joinedChannelIds: [3]
      }
    },
    channels: {
      1: {
        id: 1,
        name: "walking-on-nails",
        server_id: 1,
        messageIds: [1, 2, 3] 
      },
      2: {
        id: 2,
        name: "for-want-of-a-nail",
        server_id: 1,
        messageIds: [6]
      },
      3: {
        id: 3,
        name: "general",
        server_id: 2,
        messageIds: [4, 5]
      }
    },
    messages: {
      1: {
        id: 1,
        body: "I'm raelly hungry, could go for some pizza",
        author_id: 2,
        channel_id: 1,
        timePosted: Date Sat Sep 28 2019 01:35:02 GMT-0700 (Pacific Daylight Time)
      },
      2: {
        id: 2,
        body: "Not nails? xD",
        author_id: 1,
        channel_id: 1,
        timePosted: Date Sat Sep 28 2019 01:38:16 GMT-0700 (Pacific Daylight Time)
      },
      3: {
        id: 3,
        body: "Same, still at work >_<",
        author_id: 3,
        channel_id: 1,
        timePosted: Date Sat Sep 28 2019 01:47:07 GMT-0700 (Pacific Daylight Time)
      },
      4: {
        id: 4,
        body: "Did you eat anything today??",
        author_id: 3,
        channel_id: 3,
        timePosted: Date Sat Sep 28 2019 01:48:38 GMT-0700 (Pacific Daylight Time)
      },
      5: {
        id: 5,
        body: "Nooo kisaa",
        author_id: 1,
        channel_id: 3,
        timePosted: Date Sat Sep 28 2019 01:49:13 GMT-0700 (Pacific Daylight Time)
      },
      6: {
        id: 6,
        body: "Anyone up for some AMQ?",
        author_id: 2,
        channel_id: 2,
        timePosted: Date Sat Sep 28 2019 02:22:49 GMT-0700 (Pacific Daylight Time)
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    messageForm: ["Please make your message shorter. We've set the limit at 300 characters just because."]
  },
  session: {
    currentUserId: 3
  }
}