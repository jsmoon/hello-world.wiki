Official site: https://www.python.org/

# Setup
## Python Online
* https://repl.it/languages/python3

## Python in Linux
Most Linux distributions are including Python package. So, you can use it without install.

## Python in Windows
- Download from https://www.python.org/downloads/
    - Installing Jupyter is not easy on this. Please use Anaconda instead. -- 10/30/2019
- Installation of Anaconda includes Python package
    - Recommended if you would go further with Python

# Examples
## Print Python version
```Python
import sys
print(sys.version)
```
## Print with formatted string
```Python
print("{0} {1}!".format('Hello', 'World'))
```

# Tips
## Cheetsheets
- Python Cheatsheet!: https://www.pythoncheatsheet.org/
- [Beginners Python Cheat Sheet](https://github.com/ehmatthes/pcc/releases/download/v1.0.0/beginners_python_cheat_sheet_pcc_all.pdf) in [Python Crash Course](https://github.com/ehmatthes/pcc)

## Multithreading [S]afe and [U]nsafe
- [S] `time.sleep(seconds)` does not affect to other threads
- [S] `list`, `dictionary`, ... built-in objects in CPython -- see [GIL(Global Interpreter Lock)](https://docs.python.org/3/glossary.html#term-global-interpreter-lock).
- [U] Changing key in `dictionary`
- ...

## Test capability
- Iterable -- `hasattr(v, '__iter__')`

## 

# Tools
- Jupyter Notebook: https://jupyter.org/
    - Playground: https://jupyter.org/try

# References
- Python documentation: https://docs.python.org/
- PyPI(The Python Package Index): https://pypi.org
