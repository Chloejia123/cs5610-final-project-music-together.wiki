# Welcome to the cs5610-final-project-music-together wiki!
## Heroku Link: https://music-together-cs5610-team11.herokuapp.com/
## Available APIs

| Method | Access | Routes | Description |
| ------ | ------ | ------ | ----------- |
|GET|Public|api/auth|Test authentication user and token by user id|
|POST|Public|api/users|Register a new user|
|POST|Public|api/auth|Authenticate user and get token|
|GET|Private|api/profile/me|Get current logged-in user's profile|
|GET|Public|api/profile|Get all profiles|
|GET|Public|api/profile/user/:user_id|Get profile by user ID|
|POST|Private|api/profile|Create or update a user profile|
|DELETE|Private|api/profile|Delete profile and its associated user and posts|
|GET|Public|api/search/results/:keyword|Get search result whose name, album or artist contains the keyword|
|GET|Public|api/search/artists/:name|Get search result by the name of an artist|
|Get|Public|api/search/playlists/:keyword|Search result by the name or description of the playlist|

Notes:
The APIs under `api/search/` called the Spotify public APIs

***

## Example search criteria, summary results, and details results.

Go to [Search Page](https://music-together-cs5610-team11.herokuapp.com/search).

### **Search 'summer' under all (the default):**
![](https://github.com/Chloejia123/cs5610-final-project-music-together/blob/master/wiki/Screen%20Shot%202019-07-18%20at%205.28.25%20PM.png)
**Show details:**
![](https://github.com/Chloejia123/cs5610-final-project-music-together/blob/master/wiki/Screen%20Shot%202019-07-18%20at%205.28.38%20PM.png)

### **Search 'summer' under artists (click Artist button first, then type summer into search bar then click search):**
![](https://github.com/Chloejia123/cs5610-final-project-music-together/blob/master/wiki/Screen%20Shot%202019-07-18%20at%205.29.34%20PM.png)
**Show details:**
![](https://github.com/Chloejia123/cs5610-final-project-music-together/blob/master/wiki/Screen%20Shot%202019-07-18%20at%205.29.58%20PM.png)

### **Search 'summer' under playlists (click Playlist button first, then type summer into search bar then click search):**
![](https://github.com/Chloejia123/cs5610-final-project-music-together/blob/master/wiki/Screen%20Shot%202019-07-18%20at%205.29.00%20PM.png)
**Show details:**
![](https://github.com/Chloejia123/cs5610-final-project-music-together/blob/master/wiki/Screen%20Shot%202019-07-18%20at%205.29.25%20PM.png)