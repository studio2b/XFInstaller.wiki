#XFInstaller
Installing PHP files through git.

##new XFInstaller()
```php
$xfInstaller = new XFInstaller(String $repo, $path);
```

###String $repo
```php
$repo = "https://github.com/studio2b/XFInstaller.git";
```

###String $path
```php
$path = $_SERVER['DOCUMENT_ROOT']."/installer";
```

##XFInstaller::install()
```php
$xfInstaller->install()
```

##XFInstaller::update()
```php
$xfInstaller->update()
```

##XFInstaller::delete()
```php
$xfInstaller->delete()
```

##XFInstaller::reinstall()
```php
$xfInstaller->reinstall()
```