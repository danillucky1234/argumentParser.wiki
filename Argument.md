## Argument class
This is a class that we complete with one of the constructors.
Each argument has:
- At least one key. This is the key you will use to perform all the operations you need. [keyVariations](./Argument:-keyVariations)
- A string describing what function the key performs, why it is needed in the program
- A boolean value - is the key mandatory, or the program can work properly without it?
- The number of arguments that can accept this key.
- Possible arguments. Assume you have written an [encryption program](https://github.com/danillucky1234/encryption-machine), which can encrypt using various methods and the user can choose the method he/she wants to encrypt using. To do it, you simply pass a vector with possible arguments to the constructor and the parser will automatically check if the argument exists, if the parameter was entered correctly, etc.

You can create a lots of objects of this class to pass them to the class with the parser.

There are also functions in this class that simply return each of the parameters. However, they are encapsulated and therefore inaccessible to the user. They are necessary for the parser to be able to conveniently operate with the entered data.

We also forbid the creation of a constructor without parameters, because we don't have any setters that can fill the object data
