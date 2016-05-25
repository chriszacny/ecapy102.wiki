## Last Week Review

* Lambda expressions

        #This function:
        def f(x): 
            return x**2

        #Is equivalent in functionality to:
        g = lambda x : x**2
        
    * Lambdas are simply a way to construct anonymous functions, if you wish to do that. They can also make passing functions to other functions, such as sorted(), much more concise.


* How to deploy Virtualenvs to production?
    * In theory, re-create the virtualenv in production, with a requirements.txt file. Then pip install -r requirements.txt. If internet access is not possible, stand up a local PyPi server so pip can install from that repo (vs the standard internet based instance) 
    * If you'd rather distribute the entire interpreter, the other technology to consider would be Docker.
* Revisiting if \__name__ == '\__main__'
* site-packages
* pythonpath.pth

## Python Module of the Week - mechanize and beautifulsoup

*temp

## Introduction to Python classes

*temp

## The with keyword

*temp

## File I/O

*temp


## Database I/O

*temp


## Command Line Arguments

*temp
