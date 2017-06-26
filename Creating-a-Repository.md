### > git init
Creates a repository in the current working directory (returned by `shell.dir()`).

### ccgit.init( dir )
Creates a repository in dir and returns a [[repository handle]] to it.  For example, providing "/test" will create "/test/.git" and files within "/test" will be tracked.