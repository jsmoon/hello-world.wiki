Official site: https://www.gnu.org/software/bash/

# Setup
## Bash Online
* https://www.tutorialspoint.com/execute_bash_online.php -- can't set args
* https://repl.it/languages/bash

## Bash in Linux
Bash is a default shell for most Linux distributions

## Bash in Windows
* Install Git -- implies Bash
* Install MinGW -- implies Bash
* Use WSL(Window Subsystem for Linux) -- actually run in Linux

# Examples
* [Hello World](hello-world/bash/hello-world.sh)

# Tips
## How to modify command-line arguments in the script.
- `set -- <args>` or `set --` to clear arguments
- see linux man page -- [bash](http://man7.org/linux/man-pages/man1/bash.1.html) and find by 'set [--'.
```
# to process specific parameters only.
for _arg in "$@"; do
    shift
    case "$_arg" in
    --param1) PARAM1=true; continue;;
    esac
    set -- "$@" "$_arg"
done
```

## How to get time as specified format.
- `date +"%y%m%d_%H%M%S.%N"`
- see linux man page -- [date](http://man7.org/linux/man-pages/man1/date.1.html)

## Set colored gitdir in your prompt
- run `git-prompt.sh`
```
# setup my prompt to support git
function my_git_ps1() {
    if [ -n "$(type -t __gitdir)" ] && [ -n "$(__gitdir)" ] &&
        [ "$(readlink -f $(__gitdir))" != "$HOME/.git" ]; then
        [ -n "$(type -t __git_ps1)" ] && __git_ps1 "$@"
    fi
}

# NOTE: PROMPT_COMMAND causes side effect on command line manipulation.
# \[ and \] will affect bash command line manipulation.
_NC='\[\033[0m\]'       # no color
_Green='\[\033[0;32m\]'
_Blue='\[\033[0;34m\]'
# GIT_PS1_SHOWDIRTYSTATE drives a bit slower.

export PS1=$PS1_PREFIX$_Blue'\t '$_NC'[${PWD#${PWD%/*/*/*}/}]'$_Green'$(my_git_ps1 " (%s)")'$_NC'\$ '
```
- see [Bash Prompt HOWTO](http://www.tldp.org/HOWTO/Bash-Prompt-HOWTO/) for more information

## 

# Tools
## shellcheck

# References