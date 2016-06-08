## Topic of the Week - Python Classes

* Review of program structures as we currently know it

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

All well and good. But what if we have to display the name in a certain format based on our user's locale?

                for item in people:
                    if currentuser.locale = "EN-US":
                        item["displayname"] = '{} {}'.format(item["firstname"], item["lastname"])
                    elif currentuser.locale = "EN-GB":
                        item["displayname"] = '{}, {}'.format(item["lastname"], item["firstname"])
                    .
                    .
                    .

This if statement is going to be many hundreds of lines long. This is where classes and OOO can start to help. Perhaps we can put this in a class so we don't pollute our main module with that.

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

Now in our main module, we can do:

properly_formatted_people_domain_objects = []
for person_record in people:
    a_person_domain_object = Person(person_record.firstname, person_record.lastname)
    properly_formatted_people_domain_objects.append(a_person_domain_object)
return properly_formatted_people_domain_objects

What if we try to print a person object? You'll get something like:

<__main__.Person object at 0x10feaba90>

That's not very helpful. Python has some special methods that you can "override" to tell it how to display a person. They are __str__ and __repr__.
__str__ is intended to be a readable interpretation of the object; something the user could read and understand.
__repr__ is more intended to be a comprehensive view of the object state, and can sometimes then be useful to override to provide additional context.
I'd recommend at least implementing __repr__, (__str__ will call __repr__ and vice versa if not overridden) and if you need a nicely formatted __str__, just override that.
That said, here's how to use __str__ and __repr__. Notice I'm using the str() and repr() methods below:

class Person(object):
    def __init__(self, name):
        self.name = name

    def __repr__(self):
        return self.name

    def __str__(self):
        return '{} test!'.format(self.name)


def main():
    a = Person('chris')
    print(repr(a))
    print(str(a))


if __name__ == '__main__':
    main()

For our Person, adding print ability would ultimately look like:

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

* Functions vs methods
    * Regular non-method functions do not exist as callable entities on object instances  
    * Methods are a special type of function that exist as callable entities associated with an object instance. (With the exception of static methods, in which they are callable entities on a class definition)

            def my_function():
                pass

            type(my_function)
            <type 'function'>

            class ASDF

## Python Module(s) of the Week - Temp

    * temp