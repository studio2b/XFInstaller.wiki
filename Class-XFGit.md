#XFGit
XFGit is a class to run git commands easier.

##XFGit(Object $config)
##Object $config
```php
$config->repo
$config->user->id
$config->user->password
$config->user->name
$config->user->email
```

##XFGit::version()
XFGit::version()
XFGit->version()

version() method returns Version Information of git client.

##XFGit::help()
XFGit::help()
XFGit->help()

##XFGit::gitClone()
XFGit::gitClone([String $from, String $to])
XFGit->gitClone([String $from, String $to])
gitClone() method clones git repository to local.
You can designate a path to clone it.

##XFGit::pull()
XFGit::pull([String $to])
XFGit->pull([String $to])
pull() method pulls directories and files from git repository.

##XFGit::push()
XFGit::push(String $version, String $summary, String $description[, String $from])
XFGit->push(String $version, String $summary, String $description[, String $from])