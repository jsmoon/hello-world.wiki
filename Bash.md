# Tips
## Script Tips
### How to modify command-line arguments in the script.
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
### How to get time as specified format.
- `date +"%y%m%d_%H%M%S"`
- see linux man page -- [date](http://man7.org/linux/man-pages/man1/date.1.html)
### 

# Tools
## shellcheck
##