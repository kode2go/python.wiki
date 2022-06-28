# 1. Installing Python

Follow the instructions in the link below:

https://realpython.com/installing-python/

# 2. Install Sublime Text

https://www.sublimetext.com/

And install this package:
https://github.com/wuub/SublimeREPL

# 3. Install Spyder

Once you have installed Python on your computer you can then install Spyder by following the instructions in the link below:


https://medium.com/coderbyte/spyder-python-ide-for-absolute-beginners-89e4ea1832af

# Issues

1. Can't see pandas in sublime although visible in command prompt
- anaconda was installed first
- python path for anaconda was not linked to sublime
- go to the command prompt where it located and check it with:
```python
import sys
print(sys.executable)
```
Solution:
- link anaconda path to sublime using new build
a. Tools -> Build System -> New Build System:

```
 "cmd":["C:/Users/<user>/AppData/Local/Programs/Python/Python37-32/python.exe", "-u", "$file"],
 "file_regex": "^[ ]File \"(...?)\", line ([0-9]*)",
 "selector": "source.python"
```

b. Save it and run a new file with this python build system 

2. No SublimeREPL

3. Install pip no with anaconda