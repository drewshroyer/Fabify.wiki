The Fabify components are organized as follows:

* ```Root```
* > ```App```
* > > ```NavBar``` (on the left side) 
* > > (main component goes here)
* > > ```Continuous Play Bar```

The following routes, defined in ```App```, will render components between NavBar and Footer.

1. HomePage ```/```
2. Login  ```/login```
+ SessionForm
3. SignUp  ```/SignUp```
+ SessionForm
4. Search ```/search```
5. library ```/collection```
+ songs ```/collection/songs```
+ playlists ```/collection/playlists```
+ artists ```/collection/artists```
+ albums ```/collection/albums```
+ podcasts ```/collection/podcasts```
6. Specified Playlist 
+ ```/playlist/playlistId```
7. LikedSongs 
+ ```/collection/tracks```