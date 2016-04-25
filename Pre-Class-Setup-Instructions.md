## Python Install - OSX Instructions
* Go to https://www.python.org/
* On the 'Downloads' tab, select the Python 3.5.1 (as of this writing) button
* Once the dmg file finishes downloading, go ahead and run it
* Accept all installation defaults and enter your password when prompted
* Once the install is complete, test it:
* Open up Terminal.app
* Run python3
* You should be presented with some Python version information and an interpreter prompt, denoted by >>>
* Once you've confirmed your install, type exit() or simply close Terminal.app 
* If something goes awry, send me a message and we can work through it.

## Python Install - Windows Instructions
* [Windows MSI Installer](https://www.python.org/ftp/python/3.5.1/python-3.5.1-amd64.exe) - Python 3.5
    * Need to check the install for all users box.
* Add Python to your %PATH% Environment Variable (See Note below to easily bypass this step)
    1. win key -> <search 'thispc'> right click -> properties -> advanced system settings -> Environment Variables
    2. Create a new user variable 'PYTHON27_HOME' value: C:\Python35
    3. Create a new user variable 'PATH' value: %PYTHON27_HOME%;%PYTHON27_HOME%\Scripts
    4. win key -> cmd -> python -V

> Note: For both 64bit installs and 32bit installs there is a way to include ‘add python to the system path’ in the install steps. For the 64bit install it is a check box. In the older 32bit installer when you are on the screen that allows you to select packages and what not, scroll down to the bottom of the list. In there you’ll see ‘add to system path’ and it is x’ed out. Add it!

## Hacker Rank
* Create a Hacker Rank account if you haven't already: https://www.hackerrank.com/