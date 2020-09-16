# HTML

GET / StaticPagesController#root

# API Endpoints

### users

GET /api/users - returns the user information of current user library and for the User Search feature
POST /api/users - sign up
GET /api/users/:id/songs - returns a lists of songs in a users library 

### session

POST /api/session - log in
DELETE /api/session - log out

### songs

GET /api/songs/:id - displays a given song for a given ID

### albums

GET /api/albums/:id - displays a given album for a given ID

### playlists

GET /api/playlist/:id - displays a given playlist for a given ID
GET /api/playlists - displays all of relevant playlists (filtered by data/params)
POST /api/playlists - creates a playlist
PATCH /api/playlists/:id - edit a playlist
DELETE /api/playlists/:id - remove a playlist

### artists

GET /api/artist/:id - displays a given artist including name/discography and latest releases for a given ID
