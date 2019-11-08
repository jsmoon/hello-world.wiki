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
```{Python}
import sys
print(sys.version)
```
## Print with formatted string
```{Python}
# comment
print("{0} {1}!".format('Hello', 'World'))
# comment
```

# Tips
## Multithreading safe
- `time.sleep(seconds)`
- dictionary needs to protect by Lock when you change key

## Test capability
- Iterable -- `getattr(v, '__iter__', None) is not None`

## 

# Tools
- Jupyter Notebook: https://jupyter.org/
    - Playground: https://jupyter.org/try

# References
- Python documentation: https://docs.python.org/
- PyPI(The Python Package Index): https://pypi.org
