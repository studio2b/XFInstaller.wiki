#XFGit
XFGit is a class to run git commands easier.

##new XFGit(Object $config)
$config->repo
$config->user->id
$config->user->password
$config->user->name
$config->user->email

##XFGit::version() OR XFGit->version()
version() method returns Version Information of git client.

##XFGit::help() OR XFGit->help()

##XFGit::gitClone([String $from, String $to]) OR XFGit->gitClone([String $from, String $to])
gitClone() method clones git repository to local.
You can designate a path to clone it.

##XFGit::pull([String $to]) OR XFGit->pull([String $to])
pull() method pulls directories and files from git repository.

##XFGit::push(String $version, String $summary, String $description[, String $from]) OR XFGit->push(String $version, String $summary, String $description[, String $from])