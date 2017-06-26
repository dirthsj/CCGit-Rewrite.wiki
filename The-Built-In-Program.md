The built-in program is a simple interface which does not provide full access to the API, just as the API does not provide all git functions.  If there's something you would like added, please comment on the CC Forums Post!

The various commands are run in the current shell directory (given by shell.dir()) as if it is the repository.

It currently supports:

`git clone <url>` -- see [[Cloning a Repository]] for more information.

`git commit <message>` -- [function](https://github.com/KingofGamesYami/CCGit-Rewrite/wiki/Repository-Handle#repocommit-message-)

`git init` -- see [[Creating a Repository]] for more information.

`git pull [remote-name]` -- remote is optional, defaults to "origin"

`git push [remote-name]` -- remote is optional, defaults to "origin".  Also requires username/password authentication (ei your github acccount information)

`git addRemote <name> <url>` -- Creates a remote, which can be used by pull/push/etc.

`git addAll` --Starts tracking all files within the directory.