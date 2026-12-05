# Git Save

Git plugin script to diff, commit and push all in one command.

### Prerequisites

Intended for use on a linux system with bash. Not tested on windows.

### Installing

Copy git-save file to your bin folder and make sure it is executable.


Open the terminal in the directory you want to use,
and run the command `git save`. This will run the following git commands in order:

`git status`
`git diff HEAD`
`git commit -a`
`git push <remote> <branches>` for each chosen remote

After committing it lists the repository's remotes, then its local branches, and asks which
to push (press Enter for all; give numbers or names, or `none` to skip pushing).


## Authors

* **Joe Rothrock** - *Initial work* - [akmjoe](https://github.com/akmjoe)

## License

This project is licensed under the GPL License - see the [LICENSE.md](LICENSE.md) file for details

