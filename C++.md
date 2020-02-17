Official site: https://isocpp.org/

# Setup
## C++ Online

## C++ in Linux

## C++ in Windows


# Tools
## IDE
- VS Code

## Testing
- Google Test

## Logging
- Boost.Log

## Inspecting
- cscope, ctags
- valgrind
- gdb


# References
- [C++ Core Guidelines](http://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines), [_Korean version_](https://www.cppkorea.org/CppCoreGuidelines/)
    - [GSL: Guidelines support library](https://github.com/Microsoft/GSL)
- [Boost](http://www.boost.org/) portable C++ source libraries
- [C++ Reference](https://en.cppreference.com/) complete C++ language reference.
- [cplusplus.com](http://www.cplusplus.com/) general information about the C++ language


# Tips
## [gdb] print STL container in pretty format
```bash
mkdir -p ~/tools/gdb_printers/ && cd !$
svn co http://gcc.gnu.org/svn/gcc/trunk/libstdc++-v3/python
cat - >> ~/.gdbinit <<EOF
python
import sys
import os
sys.path.insert(0, os.environ['HOME']+'/tools/gdb_printers/python')
from libstdcxx.v6.printers import register_libstdcxx_printers
register_libstdcxx_printers (None)
end
EOF
```
- https://sourceware.org/gdb/wiki/STLSupport

## [gdb] how to set source files
- `set sysroot`
- `set substitute-path`


# Examples
