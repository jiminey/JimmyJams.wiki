
# Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### Session

* POST /api/session -login
* DELETE /api/session -logout

### Users

* POST /api/users - signup
* GET /api/users/:id - fetch a specific user's profile

### Songs

* GET /api/songs/:id- fetch a specific song
* GET /api/songs - fetch all songs
* POST /api/songs- upload/create a song
* PATCH /api/songs/:id- edit a song's attributes
* DELETE /api/songs/:id - remove a song

### Playlists

* GET /api/playlists/:id- fetch user's playlist
* PATCH /api/playlists/:id- edit a playlist's attributes

### Comments

* POST /api/comments - create a comment on a song
* DELETE /api/comments- delete a comment