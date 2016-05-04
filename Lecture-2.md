## Last Week Review

* Strings
    * Built-in function for determining length: len()
    * Slicing
    * Terminology: Function vs Method
    * Helpful string methods (paraphrased from [https://developers.google.com/edu/python/strings#devsite_header_3](https://developers.google.com/edu/python/strings#devsite_header_3)):
        * s.lower(), s.upper() -- returns the lowercase or uppercase version of the string
        * s.strip() -- returns a string with whitespace removed from the start and end
        * s.isalpha()/s.isdigit()/s.isspace()... -- tests if all the string chars are in the various character classes
        * s.startswith('other'), s.endswith('other') -- tests if the string starts or ends with the given other string
        * s.find('other') -- searches for the given other string (not a regular expression) within s, and returns the first index where it begins or -1 if not found
        * s.replace('old', 'new') -- returns a string where all occurrences of 'old' have been replaced by 'new'
        * s.split('delim') -- returns a list of substrings separated by the given delimiter. The delimiter is not a regular expression, it's just text. 'aaa,bbb,ccc'.split(',') -> ['aaa', 'bbb', 'ccc']. As a convenient special case s.split() (with no arguments) splits on all whitespace chars.
        * s.join(list) -- opposite of split(), joins the elements in the given list together using the string as the delimiter. e.g. '---'.join(['aaa', 'bbb', 'ccc']) -> aaa---bbb---ccc

## Python Text Editors / IDEs

* IDLE
* PyCharm
* Sublime Text, Atom, etc.

## Conditional / Boolean Logic / Variable Scoping

* if statement syntax

        >>> x = int(raw_input("Please enter an integer: "))
        Please enter an integer: 42
        >>> if x < 0:
        ...     x = 0
        ...     print 'Negative changed to zero'
        ... elif x == 0:
        ...     print 'Zero'
        ... elif x == 1:
        ...     print 'Single'
        ... else:
        ...     print 'More'
        ...
        More 

* Equality in Python
    * 'is' vs '=='
        * "You use == when comparing values and is when comparing identities."
            * Paraphrased from [http://stackoverflow.com/questions/2988017/string-comparison-in-python-is-vs](http://stackoverflow.com/questions/2988017/string-comparison-in-python-is-vs)
    * Boolean comparison
    * 'None'
    * 'id()' function
        * Memory address of the object

                >>> test1 = 1
                >>> test2 = test1
                >>> test3 = test2
                >>> id(test1)
                140377302549352
                >>> id(test2)
                140377302549352
                >>> id(test3)
                140377302549352

* Python indenting and scope

    * Will the print statement below work? Try it!

            >>> if 1 == 1:
            ...     asdf = 1234
            ... 
            >>> print(asdf)

    * LEGB Rule - paraphrased from: [http://stackoverflow.com/questions/291978/short-description-of-python-scoping-rules](http://stackoverflow.com/questions/291978/short-description-of-python-scoping-rules).
        * L, Local — Names assigned in any way within a function (def or lambda)), and not declared global in that function.
        * E, Enclosing function locals — Name in the local scope of any and all enclosing functions (def or lambda), from inner to outer.
        * G, Global (module) — Names assigned at the top-level of a module file, or declared global in a def within the file.
        * B, Built-in (Python) — Names preassigned in the built-in names module : open,range,SyntaxError,...


## Lists
* List syntax
    * my_list = [] # creation of empty list
    * another_list = [1,2,3]
* Accessing list data
    * Use [] notation, similar to Java / C++. 

            >>> my_list = ['red', 'blue']
            >>> print(my_list[1])
        
* Lists support slicing and many of the same functions strings support such as the len() function

        >>> my_list = ['red', 'blue', 'yellow', 'orange']
        >>> print(my_list[0:2])
        ['red', 'blue']
        >>> print(len(my_list[0:2]))
        2

* You can also easily combine two lists:

        >>> list_one = ['red', 'green']
        >>> list_two = ['yellow', 'blue']
        >>> combine_list = list_one + list_two
        >>> print(combine_list)
        ['red', 'green', 'yellow', 'blue']

* Mixing types in a list (I don't recommend doing this):

        >>> list_one = ['red', 1, True]
        >>> print(list_one)
        ['red', 1, True]

* Helpful list methods, paraphrased from: [https://developers.google.com/edu/python/lists#while-loop](https://developers.google.com/edu/python/lists#while-loop)
    * list.append(elem) -- adds a single element to the end of the list. Common error: does not return the new list, just modifies the original.
    * list.insert(index, elem) -- inserts the element at the given index, shifting elements to the right.
    * list.extend(list2) adds the elements in list2 to the end of the list. Using + or += on a list is similar to using extend().
    * list.index(elem) -- searches for the given element from the start of the list and returns its index. Throws a ValueError if the element does not appear (use "in" to check without a ValueError).
    * list.remove(elem) -- searches for the first instance of the given element and removes it (throws ValueError if not present)
    * list.sort() -- sorts the list in place (does not return it). (The sorted() function shown below is preferred.)
    * list.reverse() -- reverses the list in place (does not return it)
    * list.pop(index) -- removes and returns the element at the given index. Returns the rightmost element if index is omitted (roughly the opposite of append()).

## Loops
* for loops

        for VARIABLE_NAME in some_iterable_collection:
            do something

        for i in range(0,10):
            print(i)

* += operator

* while loops

        i = 1
        while i < 10:
            print(i)
            i += 1

* Infinite loop:

        while True:
            some repeatable operation

* break and continue

## Introduction to Functions

* What is a function?
    * Mathematics: "In mathematics, a function is a relation between a set of inputs and a set of permissible outputs with the property that each input is related to exactly one output. An example is the function that relates each real number x to its square x^2."

        * [https://en.wikipedia.org/wiki/Function_(mathematics)](https://en.wikipedia.org/wiki/Function_(mathematics))

    * My take: a function defines a reusable algorithm.

* Creating a Function in Python

        def my_function():        
            print('Hello world!')

* Function arguments (basic explanation)

        def my_function(an_integer):
            print(an_integer)

* Exiting a function

        def my_function(an_integer):
            i = 0
            if i < an_integer:
                return 'Less'
            else:
                return 'Greater than or equal'

* Functions are [first class objects](http://stackoverflow.com/questions/245192/what-are-first-class-objects) and can be assigned to variables and such:

        def my_function(an_integer):
            print(an_integer)

        function_pointer = my_function
        function_pointer(1234)

    * It may not look like it now, but this is an extraordinarily useful pattern in software engineering. It allows for implementation of the [Strategy Design Pattern](https://en.wikipedia.org/wiki/Strategy_pattern). We will talk about design patterns in Python later in the class.
    * It is also required for using things like the sorted() function.

## Homework
* Go through this google tutorial on lists and loops: [https://developers.google.com/edu/python/lists](https://developers.google.com/edu/python/lists)
* Copy the contents of this file, list1.py, to a location on your machine. 
    * https://github.com/chriszacny/ecapy102/blob/master/google-python-exercises/basic/list1.py
    * I'd suggest a working copy area of some sort.
* Modify your list1.py such that the first two tests in it pass. 
    * You can run list1.py by running your python interpreter followed by the file. Example:

            python3 list1.py 
* Extra credit: Read about [tuples](https://docs.python.org/3/library/stdtypes.html#tuple) and the [sorted function](https://docs.python.org/3/library/functions.html#sorted), and modify list1.py such that ALL tests pass.