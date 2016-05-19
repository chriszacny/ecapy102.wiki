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
    * math
    * sys
    * shutil
    * datetime

Overview
* pip
* __init__.py
* .pyc files
* site-packages
* pythonpath.pth
* py-py

## Setting up a Python project with Virtualenv

* temp

## Distributing / releasing your project

* temp

## Best practices

* temp

## Our Current Python Toolbelt

## Homework
* Register for Expedia's Public API sites if you haven't: http://hackathon.expedia.com/directory
* Test out a hotel search using the UI
* Create a Python virtualenv for yourself using the above directions
* Use pip to install the "requests" module into your virtualenv
* Now, create a test application in the Expedia public API site. Submit some test requests to the site using the UI. Take note of the API "key" associated with your application
* Now that you have the API "key", you can use python to programmatically pull data from the API. 
** Do this, and take a look at the data in PyCharm's debugger. Spend some time trying to manipulate the data, and print different representations of it to the screen.

        