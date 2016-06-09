## Topic of the Week - Python Classes - Basic Introduction

* Review of program structures as we currently know them

    * Package -> Module -> Functions, Global Variables

* What is a class?

    * https://en.wikipedia.org/wiki/Class_(computer_programming)
    * My take: a class is a way to structure and encapsulate your data in more logical formats. 
        * Consider a simple Person JSON data structure returned from an API call. 

                    people = [{"firstname": "Chris", "lastname": "Zacny"},{"firstname": "Andy", "lastname": "Doe"}]
        * What if, in your front-end application, you want to display firstname + lastname in a grid, for example: "Chris Zacny"
        * You could on the front-end, do: 

                var fullname = firstname + " " + lastname; 

        * But, as a general rule, this is potentially bad form. Always keep your processing on the server side where you can control it, and the performance. It would be better to have some sort of "displayname" entity. In theory, we could update our person JSON directly, and pass that to the client. 

                for item in people:
                    item["displayname"] = '{} {}'.format(item["firstname"], item["lastname"])

* All well and good. But what if we have to display the name in a certain format based on our user's locale?

        for item in people:
            if currentuser.locale = "EN-US":
                item["displayname"] = '{} {}'.format(item["firstname"], item["lastname"])
            elif currentuser.locale = "EN-GB":
                item["displayname"] = '{}, {}'.format(item["lastname"], item["firstname"])
            .
            .
            .

* This if statement is going to be many hundreds of lines long. This is where classes and OOO can start to help. Perhaps we can put this in a class so we don't pollute our main module with that code.

        class Person(object):
            def __init__(self, firstname, lastname):
                self.firstname = firstname
                self.lastname = lastname
                self.displayname = self.calculate_display_name()

            def calculate_display_name(self):
                if currentuser.locale = "EN-US":
                    return '{} {}'.format(self.firstname, self.lastname])
                elif currentuser.locale = "EN-GB":
                    return '{}, {}'.format(self.firstname, self.lastname])

* Now in our main module, we can do:

        properly_formatted_people_domain_objects = []
        for person_record in people:
            a_person_domain_object = Person(person_record.firstname, person_record.lastname)
            properly_formatted_people_domain_objects.append(a_person_domain_object)
        return properly_formatted_people_domain_objects

* Explanations

* What if we try to print a person object? You'll get something like:

        <__main__.Person object at 0x10feaba90>

* That's not very helpful. Python has some special methods that you can "override" to tell it how to display a person. They are \__str\__ and \__repr\__.

    * \__str\__ is intended to be a readable interpretation of the object; something the user could read and understand.
    * \__repr\__ is more intended to be a comprehensive view of the object state, and can sometimes then be useful to override to provide additional context in a log file, for example.

* I'd recommend at least implementing \__repr\__, (\__str\__ will call \__repr\__ and vice versa if not overridden) and if you need a nicely formatted \__str\__, just also override that.

* That said, here's how to use \__str\__ and \__repr\__ in a mock person example. Notice I'm using the str() and repr() methods below:

        class MockPerson(object):
            def __init__(self, name):
                self.name = name

            def __repr__(self):
                return self.name

            def __str__(self):
                return '{} test!'.format(self.name)


        def main():
            a = MockPerson('chris')
            print(repr(a))
            print(str(a))


        if __name__ == '__main__':
            main()

* For our Person, adding print ability would ultimately look like:

        class Person(object):
            def __init__(self, firstname, lastname):
                self.firstname = firstname
                self.lastname = lastname
                self.displayname = self.calculate_display_name()

            def calculate_display_name(self):
                if currentuser.locale = "EN-US":
                    return '{} {}'.format(self.firstname, self.lastname])
                elif currentuser.locale = "EN-GB":
                    return '{}, {}'.format(self.firstname, self.lastname])

            def __repr__(self):
                return self.displayname

* Do I have to use classes in my coding?

    * While they can be useful in code organization, for the most part, no. In fact, classes can be much more CPU and memory intensive than functional programming. But you will undoubtedly need to call methods on classes of modules that you use, and may need to construct objects. 
* Functions vs methods
    * Regular non-method functions do not exist as callable entities on object instances  
    * Methods are a special type of function that exist as callable entities associated with an object instance. (With the exception of static methods, in which they are callable entities on a class definition)

            def my_function():
                pass

            type(my_function)
            <type 'function'>

            class ASDF

## Class Coding Time Practice Exercise / Homework

* Create a Python module that will call the [Expedia Hotel-Search API](http://hackathon.expedia.com/node/1911) mentioned in the lecture 4 and encapsulate the returned JSON into a 'Hotel' class. Instantiate object references for the new class and add them to a list. Finally, iterate over the list and print the hotel name and city to the screen, on its own line as such:

            Red Lion Inn, Seattle
            The Hilton, Bellevue
            etc.

* Make sure to print them by simply doing something like - print(hotel_item)

## Advanced Homework

* If you are interested in getting more into OOO, do this:
    * Consider the giant if statement mentioned above. What if another requirement came along to display something else about a Person based on a user's locale based on some additional data, such as age. This would require in another giant if statement. How might you solve the multiple giant "if statement" problem in Person?
        * Hint: Here are some potential approaches. One involves [subclassing or inheritance](https://en.wikipedia.org/wiki/Inheritance_(object-oriented_programming)), and another, [object composition](https://en.wikipedia.org/wiki/Object_composition). We've briefly touched on composition before. Take a look at:

            * https://github.com/chriszacny/ecapy102/blob/master/design_patterns/strategy_example.py
    * Don't be afraid to reach out to me for office hours help on this one if you haven't seen composition or inheritance. They are not trivial topics and can take years to master.