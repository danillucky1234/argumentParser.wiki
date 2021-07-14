## std::vector\<std::string> getArguments() const

This function, like all other functions in [this class](./Argument), does not take any parameters and does not modify any field in the class.  

This function returns a vector of strings - these are arguments that have either been passed to the program by the user or are possible arguments that this key can take.  

What makes it different from the others, it can throw an exception, even with different causes. Let's talk about them in more detail:  
- If the key doesn't require arguments and we try to access it and take the parameters, the program will throw an exception with the words:  
`This key doesn't require any arguments!`  
- If the key can accept parameters, but for some reason the user didn't pass them, an exception will be thrown with the words:  
 `This key doesn't have any arguments`.  

You can read more about exceptions and how to catch them [here](./Exception).  
