## Overview and Logistical Notes

## Last Week Extra Concepts and Review

* Lambda expressions

        # This function:
        def f(x): 
            return x**2

        # Is equivalent in functionality to:
        g = lambda x : x**2

        # A lambda with no arguments:
        h = lambda: print('Test!')
        
    * Lambdas are simply a way to construct anonymous functions, if you wish to do that. They can also make passing functions to other functions, such as sorted(), much more concise.


* How to deploy Virtualenvs to production?
    * In theory, re-create the virtualenv in production, with a requirements.txt file. Then pip install -r requirements.txt. If internet access is not possible, stand up a local PyPi server so pip can install from that repo (vs the standard internet based instance) 
    * If you'd rather distribute the entire interpreter, the other technology to consider would be Docker.
        * https://docs.docker.com/engine/userguide/containers/dockerizing/
* Revisiting if \__name__ == '\__main__'
    * This block of code is used to define an entry point into your program, but it primarily helps with the following situation. Using the code below, Developer 'A' is working on hello.py, and needs a module from Developer 'B', second_module.py. Developer 'B' develops second_module.py and passes it off to Developer 'A' to use. Developer 'A' does not inspect the code and happily attempts to import it in their hello.py module. Notice I am __not__ using the if \__name__ == '\__main__' code below. Try running 'python3 hello.py' and see what happens.

            hello.py
                import second_module
                def main():
                    second_module.do_something()

                main()

            second_module.py
                def do_something():
                    print('Test!')

                # I want to test do_something, so I'm going to call it below.
                do_something()

* So what happened? Well, when Developer 'A' called 'import second_module', the do_something function ran **before** the main function because it is in the global execution scope. Then, main is properly called, calling do_something again. The way this should have been avoided, would have been for Developer 'B' to enclose their test of do_something in the if \__name__ == '\__main__' block of code. This code tests to see what context the module is being called from. If it is being imported from another module, it is NOT the \__main\__ context, and so the code in if \__name__ == '\__main__' will not be executed.

* site-packages

    * This is where all your externally installed modules get put, specifically, when you install them using pip. 

* pythonpath.pth

    * As you develop your Python project(s), you may start to develop a complex folder structure. For example:

            PackageA
                module1.py
            PackageB
                module2.py
            MainPackage
                main.py

    * The problem occurs when you try to import module1 or module2 from main.py. To enable this, you can do one of three things: 
        * Place a pythonpath.pth file in your site-packages directory. It is simply a file that tells the Python interpreter where to look for files. It might look like the following:
                
                /Users/czacny/Development/mm.repo/Apollo/operational/python/
                /Users/czacny/Development/mm.repo/Apollo/operational/python/monitoring/graphite_data_collectors
                /Users/czacny/Development/mm.repo/Apollo/operational/python/common/

        * Modify your PYTHONPATH environment variable to point to the necessary package directories that contain the modules you need
        * Develop a setup script for your module, host it on PyPi (internal or external) and install it using pip.

## Topic of the Week - Input, Output, using Python as an ETL (Extract, Transform and Load) Tool

* Basic File I/O
    * Demo
    * with keyword
* CSV I/O
    * Demo
    * DictReader and DictWriter
    * casefold
* XLSX (Excel 2007+) I/O

    * http://openpyxl.readthedocs.io/en/default/
    * Remember to use a virtualenv for third party modules

            pip install openpyxl
    * Demo

* JSON I/O
    * Use the json module and associated function 
    * Demo

* Database I/O - SQL Server

    * This example is only supported on Windows...
        * Linux and OSX are supported, but I haven't had a chance to configure them appropriately.

    * http://www.pymssql.org/en/latest/

            pip install openpyxl

        * On Windows, you need to go through three specific steps to get it loaded after you pip install it: http://pymssql.org/en/v2.1.2/freetds.html#windows
    * Demo on Windows VM

## Python Module(s) of the Week - Browser Automation with mechanize and beautifulsoup

* As of this writing, mechanize only appears to be supported on Python 2
    * http://stackoverflow.com/questions/31774756/installing-mechanize-for-python-3-4

* Use mechanize to fill out web forms (such as login pages) and beautiful soup to parse the resultant DOM
        
        temp

* If you are interested in web scraping and browser automation, definitely take a look at:

    * http://scrapy.org/
    * Look into the details of requests: http://docs.python-requests.org/en/master/
    * JavaScript browser automation tools. Even though this is a Python course, for dealing with complicated pages with a lot of JavaScript, you'll definitely want to look there since these libraries have better native support for dealing with client side code.
        * http://phantomjs.org/
        * http://casperjs.org/ 

## Homework

* Think of some websites that contain data files, or even just sites with data themselves that might be useful to automatically download and analyze every so often. Try to set up a simple script that goes to the site, gets that data, and saves it locally to your hard disk.
    * Examples:
        * https://kingcountyparks.org/
        * http://www.wsdot.wa.gov/