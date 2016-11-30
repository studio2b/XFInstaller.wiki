#XFInstaller
Installing PHP files through git.
This class requires XFGit Class.

##new XFInstaller()
```php
$xfInstaller = new XFInstaller(String $repo, String $path);
```
If you use XFInstaller class, you must make a instance.

###String $repo
```php
$repo = "https://github.com/studio2b/XFInstaller.git";
```
$repo is a git repository address that there are directories and files to clone.

###String $path
```php
$path = $_SERVER['DOCUMENT_ROOT']."/installer";
```
$path is a place which the files save to.

##XFInstaller::install()
```php
$xfInstaller->install();
```
install() method clones directories and files from git repository to a designated path.

##XFInstaller::update()
```php
$xfInstaller->update();
```
update() method pull directories and files from git repository to a designated path. 

##XFInstaller::delete()
```php
$xfInstaller->delete();
```
delete() method removes a directory of a designated path recursively.

##XFInstaller::reinstall()
```php
$xfInstaller->reinstall();
```
reinstall() methods removes a directory and pulls directories and files.
This is a sequence of delete() and install();