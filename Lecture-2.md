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


## Loops
* for loops

        for VARIABLE_NAME in some_iterable_collection:
            do something

        for i in range(0,10):
            print(i)

* while loops

        i = 1
        while i < 10:
            print(i)
            i += 1

* Infinite loop:

        while True:
            some repeatable operation
