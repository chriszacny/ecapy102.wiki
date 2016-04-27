## Introductions (10 min)

* Lightning intros (30 seconds)

## The Python Interpreter and Basic Screen Printing (10 min)

* Python Overview
* https://docs.python.org/3/tutorial/interpreter.html
* Practice: 
    * Start the python interpreter
    * print 'Hello World!' to your screen
    * exit out of the interpreter

## IDLE (5-10 min)

* Opening and using IDLE 
* Reference: https://docs.python.org/3/library/idle.html

## Variables, Primitive Data Types and basic Strings (10 min)

* https://docs.python.org/3/tutorial/introduction.html
* Comments
* type()
* Integers, Floating Point, decimal module
    * What is the type of the variable from this expression? number = 3 * 0.5
    * https://docs.python.org/2/tutorial/floatingpoint.html
* Strings
    * format()
    * Introduction to slicing
* Practice:
    * Create a variable as such:
        
            my_string = 'I like dogs'
    * Using slicing notation, write a statement that prints 'dogs' from the string above. Here is an example where I print 'I like':

            print(my_string[0:6])

## Conditional / Boolean Logic (5-10 min)

* https://docs.python.org/3/tutorial/controlflow.html
* Syntax
* Practice:
    * Create a program that checks if 1 is less than 2. If it is, print out '1 is less than 2!'.

## Loops (5-10 min)

* https://docs.python.org/3/tutorial/controlflow.html
* Syntax
* for, while, range()
* Practice:
    * Create a program that prints out all of the integers from 1 to 100.
        * Extra credit: If the integer is 1, print 'At the bottom of the range'. If the integer is 100, print 'At the top of the range'. Else, just print the integer. 

## Next Steps and Homework
* Office Hours: TBD
* [Hacker Rank](https://www.hackerrank.com/domains)
    * Sign up if you haven't already and poke around in Domains. Tons of cool challenges here!
* Essential Homework
    * https://www.hackerrank.com/challenges/py-hello-world
    * https://www.hackerrank.com/challenges/python-loops
        * HINT: You will need to use the [input()](https://docs.python.org/3/library/functions.html#input) function to take input from the user
        * HINT: You can calculate exponential values by using a double star. 

                >>> 2**2
                4
                >>> 3**2
                9
                >>> 2**3
                8
* Recommended Homework
    * Make your way through the following Google Python tutorial sections. Ignore what they say about avoiding Python 3:
        * https://developers.google.com/edu/python/introduction
        * https://developers.google.com/edu/python/strings
        * Exercise File: https://developers.google.com/edu/python/google-python-exercises.zip