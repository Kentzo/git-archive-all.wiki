> [!WARNING]
> OUTDATED, see `git_archive_all.py --help`

## Install Python If You Don't Have It Installed

_Skip this paragraph if you know you have installed Python_

Since this script is written in [Python][], you need to install python first --
however, probably you don't need to do so, since most Linux distributions have
it installed by default. If you are unsure whether Python is installed on you
computer, run `python --version` in your shell. If you see a version number
printed, that means you have installed Python.

If you haven't installed python, see
[this page](http://wiki.python.org/moin/BeginnersGuide/Download). If you are
working on Windows, there is also a
[video on Youtube](http://youtu.be/4Mf0h3HphEA) teaching you how to install
python on Windows.

## Download git-archive-all and Use It
First, visit [git-archive-all homepage][git-archive-all] and download
[the git-archive-all script](https://raw.githubusercontent.com/Kentzo/git-archive-all/master/git_archive_all.py) and name it `git-archive-all`.

### If you are working on a Mac with homebrew installed
Run the following:
`brew install git-archive-all`

### If you are working on a UNIX-like system

Use the make command to put the script to the /usr/local

**Or**

Give this file execute permission:

    chmod +x git-archive-all

Then copy this script to one of your directory in the
[PATH environment variable](http://en.wikipedia.org/wiki/PATH_(variable\))
and switch your working directory to the root directory of your Git repository.
Run the following command to archive the Git repository and its submodules:

    git-archive-all [archive-file-name.format]

If the above command does not work (probably because your Python interpreter
executable is installed somewhere other than `/usr/bin`), try:

    python /path/to/git-archive-all [archive-file-name.format]

For example:

    git-archive-all my-archive.tar.gz

Then a compressed file `my-archive.tar.gz` will appear in your working
directory. You don't need to specify a compression format like the Git's
Archive command -- git-archive-all will decide the format based on the
suffix of your file name, such as [tar.gz][tar], [zip][].

### If you are working on Windows

Copy this script somewhere, launch
[Command Prompt](http://en.wikipedia.org/wiki/Command_Prompt) and switch the
working directory to the root of the Git repository. Then use the following
command to archive the Git repository and its submodules:

    python X:\path\to\git-archive-all [archive-file-name.format]

For example:

    python C:\python_scripts\git-archive-all my-archive.zip

Then a compressed file `my-archive.zip` will appear in your working directory.
You don't need to specify a compression format like the Git's Archive command --
git-archive-all will decide the format based on the suffix of your file name,
such as [tar.gz][tar], [zip][].

## More

The git-archive-all script has some other powerful features. Don't miss its [README](https://github.com/Kentzo/git-archive-all/blob/master/README.rst).



_Edited version of [Archive a Git Superproject and Its Submodules](http://www.topbug.net/blog/2012/03/31/archive-a-git-superproject-and-its-submodules/) by [Hong Xu](http://www.topbug.net)_


[Python]: http://www.python.org
[git-archive-all]: https://github.com/Kentzo/git-archive-all
[tar]: http://en.wikipedia.org/wiki/Tar_(file_format)
[zip]: http://en.wikipedia.org/wiki/ZIP_(file_format)