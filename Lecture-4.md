## Last Week Review

* Functional Programming by Example
* Keyword Arguments Example / Review
* Homework review


## Packages and Modules

Definitions
* Package: A directory of Python modules.
* Module: A Python source file.

![Figure 1](https://github.com/chriszacny/ecapy102/blob/master/wiki_resources/images/packages_and_modules.png)

* Using Standard Library Modules
    * datetime

            datetime.datetime.now()

    * os

            import os
            print(os.path.dirname('/usr/bin'))
    * shutil
    * math
    * sys

* from and import keywords

* Community Modules

    * https://pypi.python.org/pypi
    * To install a module into your Python environment, use the pip tool. In our case, pip3

        pip install requests

    * Once installed, you can use it per its documentation in your scripts. Usually, you just import it.
    * Modules are carefully versioned in pypi. Thus, you have the ability to get particular versions. What if you want to test more than one version at once?

## Setting up a Python Virtualenv

* Make sure you have virtualenv by running virtualenv on your command prompt
* If you run that, and don't have it, you need to do:

        pip install virtualenv

* Windows users, if the directory isn't in your PATH environment variable you may need to run pip from its installed location.
* Now, create a new folder in your Users directory. Call it something like test_python_virtual_env.
* Then do:
        
        virtualenv -p python3 /Users/czacny/test_python_virtual_env

* You should get something like:

        Running virtualenv with interpreter /Library/Frameworks/Python.framework/Versions/3.5/bin/python3
        Using base prefix '/Library/Frameworks/Python.framework/Versions/3.5'
        New python executable in /Users/czacny/test_python_virtual_env/bin/python3
        Also creating executable in /Users/czacny/test_python_virtual_env/bin/python
        Installing setuptools, pip...done.

* Now you can do /Users/czacny/test_python_virtual_env/bin/python to run your individual python environment. You can create as many virtual environments as you want. And you can use the pip that gets installed with each to install different versions of modules to different environments, should you choose to do that.

* Recognize and be cognizant of which Python interpreter / tool you are using. When in doubt, fully qualify it like:

    * /Users/czacny/test_python_virtual_env/bin/python

* Instead of:

    * python

* __init__.py
* .pyc files
* site-packages
* pythonpath.pth
* py-py

## Creating your own Python Package

* Start by creating a package directory camel case, such as: MyTestPackage.
* Next, in this directory, create a README file, that explains installation instructions, and a requirements.txt file that an installer can use to install the requirements your module depends on via:

        pip install -r requirements.txt

* Now, create a subdirectory called my_test_package
* In that directory, create an empty file called __init__.py
* Also create a tests directory
* Now, you can begin to create module files  
* Development Methodology: Typically you would begin by writing a test case that your module attempts to solve, for example calling an API. You'd do this in a new module in the tests directory. You would then run those tests and initially they would fail because you hadn't developed the module yet. You would write the module to conform to the test cases until they ultimately passed. This is known as Test Driven Development. 

## Homework
* Register for Expedia's Public API sites if you haven't: http://hackathon.expedia.com/directory
* Test out a hotel search using a command line tool like cURL

        curl 'http://terminal2.expedia.com:80/x/hotels?maxhotels=10&location=47.6063889%2C-122.3308333&radius=5km&apikey=PASTE_YOUR_KEY_HERE'

* Create a Python virtualenv for yourself using the above directions
* Use pip to install the "requests" module into your virtualenv
* Now, create a test application in the Expedia public API site. Submit some test requests to the site using the UI. Take note of the API "key" associated with your application
* Now that you have the API "key", you can use python to programmatically pull data from the Expedia API. 
** Do this, and take a look at the data in PyCharm's debugger. Spend some time trying to manipulate the data, and print different representations of it to the screen.

        