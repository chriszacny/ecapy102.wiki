## Topic of the Week - Python Classes

* Review of program structures as we currently know it

    * Package -> Module -> Functions, Global Variables

* What is a class?

    * https://en.wikipedia.org/wiki/Class_(computer_programming)
    * My take: a class is a way to structure and encapsulate your data in more logical formats. 
        * Consider a simple Person JSON data structure returned from an API call. 

                    person = [{"firstname": "Chris", "lastname": "Zacny"},{"firstname": "Andy", "lastname": "Doe"}]
        * What if, in your front-end application, you want to display firstname + lastname in a grid, for example: "Chris Zacny"
        * You could on the front-end, do: 

                var fullname = firstname + " " + lastname; 

        * But, as a general rule, this is potentially bad form. Always keep your processing on the server side where you can control it, and the performance. It would be better to have some sort of "displayname" entity. In theory, we could update our person JSON directly, and pass that to the client. 

                for item in person:
                    item["displayname"] = '{} {}'.format(item["firstname"], item["lastname"])

All well and good. But what if we have to display the name in a certain format based on our user's locale?

                for item in person:
                    if currentuser.locale = "EN-US":
                        item["displayname"] = '{} {}'.format(item["firstname"], item["lastname"])
                    elif currentuser.locale = "EN-GB":
                        item["displayname"] = '{}, {}'.format(item["lastname"], item["firstname"])
                    .
                    .
                    .

This if statement is going to be many hundreds of lines long. This is where classes and OOO can start to help.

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