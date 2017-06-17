### repo.commit( message )
commits all tracked files with the commit message `message`

### repo.pull( remote )
pulls updates from `remote`

### repo.push( remote )
pushes updates to `remote`

### repo.addRemote( name, url )
Adds a remote named `name`, with the URL `url`

### repo.getRemoteNames()
Returns a table of remotes available

### repo.addAll()
Starts tracking all files

### repo.login( username, password )
Logs you into git. This provides authentication for methods like push or pull.

### repo.status()
Returns a table of tables of the status of various files.  Best way to figure this one out is to use it :)

### repo.diff()
Returns a list of diffs.

### repo.fetch()
Fetches things.  I guess.  I've never used fetch myself, so if someone would confirm this does what you want, that'd be great.

### repo.merge()
Merges things.