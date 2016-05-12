## Last Week Review

* Homework review

## Best Practices - Python Script Structure

    def main():
        do stuff


    if __name__ == '__main__'
        main()

* We'll talk more about why this is important when we talk in depth about modules and packages.

## Data Structures

* Lists
* Dictionaries
    * Based on core computer science concept - [Hash Tables](https://en.wikipedia.org/wiki/Hash_table). Or, more simply a key-value pair data structure.
    * Defined using braces - {}

            my_dictionary = {}
            my_dictionary['key_number_one'] = 1234
            my_dictionary['key_number_two'] = 5678
            print(my_dictionary['key_number_one'])

    * Very useful data structure. Used in conjunction with lists to implement JSON in Python.
    * Keep in mind that a dictionary is unordered.

* Tuples
    * Defined using parentheses - ()

            my_tuple = ('asdf', 'qwerty')
            print(my_tuple[0])

    * Tuples are similar to lists, but they are immutable, meaning, they can't be modified after they are defined

* Lists vs Tuples

        Tuples are fixed size in nature whereas lists are dynamic.
        In other words, a tuple is immutable whereas a list is mutable.

        You can't add elements to a tuple. Tuples have no append or extend method.
        You can't remove elements from a tuple. Tuples have no remove or pop method.
        You can find elements in a tuple, since this doesn’t change the tuple.
        You can also use the in operator to check if an element exists in the tuple.
        Tuples are faster than lists. If you're defining a constant set of values and all you're ever going to do with it is iterate through it, use a tuple instead of a list.
        It makes your code safer if you “write-protect” data that does not need to be changed. Using a tuple instead of a list is like having an implied assert statement that this data is constant, and that special thought (and a specific function) is required to override that.
        Some tuples can be used as dictionary keys (specifically, tuples that contain immutable values like strings, numbers, and other tuples). Lists can never be used as dictionary keys, because lists are not immutable.
    * Paraphrased from: http://stackoverflow.com/questions/1708510/python-list-vs-tuple-when-to-use-each

## Functions In Depth

* Returning from a function - something is ALWAYS returned, even if you don't specify a return statement.

        def testing():
            print('test')

        return_value = testing()
        print(return_value)

* That's right, **None** is what is returned.

* Arguments to a function
    * Positional Arguments

            def example(first_arg, second_arg):

    * Default Arguments

            def example(first_arg, second_arg=12345, third_arg='asdf'):
            
            example('some value')

    * Keyword Arguments

            def example(first_arg, second_arg=12345, third_arg='asdf')

            example('some value', third_arg='qwerty', second_arg=9876)

        * Keyword arguments must follow positional arguments

        * Important Concept: _When a final formal parameter of the form **name is present, it receives a dictionary (see Mapping Types — dict) containing all keyword arguments except for those corresponding to a formal parameter. This may be combined with a formal parameter of the form *name (described in the next subsection) which receives a tuple containing the positional arguments beyond the formal parameter list. (*name must occur before **name.)_
            * Paraphrased from: https://docs.python.org/3/tutorial/controlflow.html#defining-functions

                def example(**keywords):
                    print(keywords['a_name'])

                example(a_name='Chris')

    * Arbitrary Arguments

        * Per the above, you can define an arbitrary number of arguments using *name.

            def example(*arguments):
                print(arguments[0])
                print(arguments[1])

            example(1,2)

## Functional Programming by Example - sorted()

* As a review from last week, I mentioned that functions are first class objects and that they could be assigned to variables.

        def my_function(an_integer):
            print(an_integer)

        function_pointer = my_function
        function_pointer(1234)

* This is an example of **functional programming**. Python takes advantage of functional programming in several key ways. One of them, is its very own sorted() function. As a simple example, here is how sorted() works without using functional programming:

        >>> my_list = [('red', 3), ('blue', 7), ('green', 1)]
        >>> sorted(my_list)
        [('blue', 7), ('green', 1), ('red', 3)]

* So by default, the sorted() function is looking at the first entity in each tuple, and is sorting by that. But what if we want to define our own sorting behavior, in that, we want to sort by the second element in the tuple? For that, we need to define a custom "key" function.

        >>> my_list = [('red', 3), ('blue', 7), ('green', 1)]
        >>> sorted(my_list, key=a_sorting_function)

    The value of the key parameter should be a function that takes a single argument and returns a key to use for sorting purposes. But what does the function look like?

        def a_sorting_function(input_record):
            return input_record[1]

        my_list = [('red', 3), ('blue', 7), ('green', 1)]
        sorted(my_list, key=a_sorting_function)
        [('green', 1), ('red', 3), ('blue', 7)]

    So effectively, we are giving it the record to do the sorting by. 

    Finally, you can reverse a sort by using the reverse keyword argument:

        def a_sorting_function(input_record):
            return input_record[1]

        my_list = [('red', 3), ('blue', 7), ('green', 1)]
        sorted(my_list, key=a_sorting_function, reverse=True)
        [('blue', 7), ('red', 3), ('green', 1)]

## If we have time
* List comprehensions

    * A list comprehension consists of brackets containing an expression followed by a for clause, then zero or more for or if clauses

            squares = [x**2 for x in range(10)]

* Lambda Expressions

    * Small anonymous functions can be created with the lambda keyword. This function returns the sum of its two arguments: 

            lambda a, b: a+b

* Sets

    * Unordered collection, no duplicates.
    * {'asdf','qwerty'} or set()
        * I don't like using curly braces when creating sets. It is too much like a dictionary. In fact, if you just do {} that creates a dictionary, not a set. Please use the set() function instead.

## Homework

* https://www.hackerrank.com/challenges/python-tuples
* Read through this and follow the instructions regarding typing out the program: http://learnpythonthehardway.org/book/ex39.html
* Pick and choose three exercises to solve: http://www.w3resource.com/python-exercises/python-functions-exercises.php
    * Don't pick 1, 2, or 3. These are too easy.
* The goal with these are to get you to practice typing Python code. Try to get 1-3+ hours of practice in with this homework.

        