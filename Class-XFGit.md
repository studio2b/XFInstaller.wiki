#XFGit
XFGit is a class to run git commands easier.

##XFGit()
```php
Usages
$git = new XFGit(Object $config);
```
##Object $config
Usages
```php
$config = new stdClass();
$config->repo = "https://github.com/studio2b/XFInstaller.git";
$config->user->id = "YourGithubId";
$config->user->password = "YourGithubPassword";
$config->user->name = "YourName";
$config->user->email = "youremail@address.com";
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