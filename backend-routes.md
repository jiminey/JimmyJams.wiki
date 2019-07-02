
# Routes
## HTML
* GET / StaticPagesController#root
## API Endpoints
### Session
* POST /api/session -login
* DELETE /api/session -logout
### Users
* POST /api/users - signup
* GET /api/users/:id - find a single user (user show page)
### Songs
* GET /api/songs/:id- fetch a specific song
* GET /api/songs - fetch all songs
* POST /api/songs- upload/create a song
* PATCH /api/songs/:id- edit a song's attributes
* DELETE /api/songs/:id - remove a song

### Playlists
* GET /api/playlists/:id- fetch a specific playlist
* GET /api/playlists - fetch all user's playlists
* POST /api/playlists- create a playlist
* PATCH /api/playlists/:id- edit a playlist's attributes
* DELETE /api/playlists/:id - remove a playlist


### Comments
* POST /api/comments - create a comment on a song
* DELETE /api/comments- delete a comment