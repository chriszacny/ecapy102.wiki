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

What if we try to print a person object?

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