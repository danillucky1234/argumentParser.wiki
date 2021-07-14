## ArgumentParser class

This class has the following fields:  
 - A vector of possible arguments. In this vector the programmer adds all possible keys, description to the key and other fields of the Argument class.  
 - Number of mandatory keys. When we take a vector [possibleArguments](./ArgumentParser:-possibleArguments), we increment the number of mandatory keys, so that later in the [parseArgs](./ArgumentParser:-parseArgs) function we can check whether all the necessary keys have been passed by the user.  
- A vector of arguments that the user will pass. When the function [parseArgs](./ArgumentParser:-parseArgs) will be executed we will read all the parameters passed to the main function and write them into this vector.  

And also these functions:  
- [getIndexFromVectorInWhichSearchKey](./ArgumentParser:-getIndexFromVectorInWhichSearchKey). This function helps us to find the index of the required key in the vector.  
- [addArgument](./ArgumentParser:-addArgument). The function to add a new, possible argument (key) to the parser  
- [parseArgs](./ArgumentParser:-parseArgs). It takes each argv argument and looks for the required vector from possibleArguments, checks if it is a required parameter - increases the counter. If at the end the number of required keys does not match, then throws an exception saying that there are not enough required keys. Also checks possibleArguments nargs (number of parameters that the given key must accept) and reads the same number of arguments into the vector, if there are not enough arguments (argc has fewer unreadable elements than required for the given key), then throw exception. Writes all keys into another vector - realArguments, so that later we can take definition, arguments and other values from realArguments in other functions  
- [getArgumentsByKey](./ArgumentParser:-getArgumentsByKey). The function returns a vector with the arguments of the key we need, if they are  
- [getDefinitionByKey](./ArgumentParser:-getDefinitionByKey). Returns the description of the key  
 - [isUsedTheKey](./ArgumentParser:-isUsedTheKey). Returns a boolean value of whether the given key was used. This function may be needed if the key does not take any arguments, but its appearance will affect program execution.  
