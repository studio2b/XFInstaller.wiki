#XFGit
XFGit is a class to run git commands easier.
This class requires XFShell Class.

##XFGit()
Usages
```php
$git = new XFGit(Object $config);
```
###Object $config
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
```php
XFGit::version()
$xfGit->version()
```
version() method returns Version Information of git client.

##XFGit::help()
```php
XFGit::help()
$xfGit->help()
```

##XFGit::gitClone()
```php
XFGit::gitClone([String $from, String $to])
$xfGit->gitClone([String $from, String $to])
```
gitClone() method clones git repository to local.
You can designate a path to clone it.

###String $from
$from is a git repository.
```php
$from = "https://github.com/studio2b/XFInstaller";
```

###String $to
$to is a path which repository will be copied.
Absolute path or relative path is OK.
```php
$to = $_SERVER['DOCUMENT_ROOT']."/installer";
```

##XFGit::pull()
```php
XFGit::pull([String $to])
$xfGit->pull([String $to])
```
pull() method pulls directories and files from git repository.

###String $to
$to is a path which repository will be copied.
Absolute path or relative path is OK.
```php
$to = $_SERVER['DOCUMENT_ROOT']."/installer";
```

##XFGit::push()
```php
XFGit::push(String $version, String $summary[, String $description, String $from])
$xfGit->push(String $version, String $summary[, String $description, String $from])
```

###String $version
###String $summary
###String $description
###String $from
$from is a path of local.
```php
$from = $_SERVER['DOCUMENT_ROOT']."/installer";
```