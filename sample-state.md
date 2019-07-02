```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jiminey",
                user_song_id: [1, 2],
                user_comment_id: [32]

            },
            2: {
                id: 2,
                username: "musiclover94",
                user_song_id: [2],
                user_comment_id: [55]

            }
        },
        songs: {
            1: {
                id: 1,
                title: "All Stars",
                user_id: [1 , 2]
                
            },
            2: {
                id: 2,
                title: "Call Me Maybe",
                user_id: [2]
            }                      
        },
        playlists: {
            12: {
                id: 12,
                title: "My HeartBreak Playlist",
                user_id: [1]
                 
                },
        comments: {
            32: {
                id: 32,
                body: "This song is wicked cool!"
                song_id: [1]
                user_id: [1]
                },

            55: {
                id: 55,
                body: "Sick drop!!!"
                song_id: [1]
                user_id: [2]
                    }
                }
            },
            ui: {
                loading: true / false
            },
            errors: {
                login: ["Incorrect username/password combination"],
                    uploadSong: ["Song title cannot be blank"],
            },
            session: { currentUserId: 24 }
}



