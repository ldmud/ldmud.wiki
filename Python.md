# Introduction
Since LDMud 3.5 the driver can be compiled with Python support. The primary purpose of the Python support is the implementation of additional efuns in Python. Python offers a wide range of additional libraries that can be made available to LPC code this way.

# First Steps
## Prerequisites
LDMud 3.5 and Python 3 (3.7 or later recommended) is needed. Python support must be explicitly activated when compiling LDMud:
```shell
./configure --enable-use-python
make
```

## Python startup script
When LDMud is started a Python script is executed. The default script is `startup.py` in the mudlib directory. The default can be changed with the `--with-python-script=...` option for `configure`. A different script can also be given on the command line of ldmud:
```shell
./ldmud --python-script ../python/startup.py
```

The location of the script is interpreted relative to the mudlib directory.

A simple startup script would be:
```python
import ldmud

def hello_world():
    print("Hello, world!")
    return 1

ldmud.register_efun("hello", hello_world)
```
This script adds an efun named `hello()` that will print a string on standard output of the driver (not to the player!) and return 1.
