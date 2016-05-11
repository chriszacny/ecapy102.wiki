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
* Tuples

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

## Functional Programming - a Mental Shift

* As a review from last week, I mentioned that functions are first class objects and that they could be assigned to variables.

        def my_function(an_integer):
            print(an_integer)

        function_pointer = my_function
        function_pointer(1234)

* Python takes advantage of functional programming in several key ways. One of them, is its very own sorted() function.

        def my_function(an_integer):
            print(an_integer)

        