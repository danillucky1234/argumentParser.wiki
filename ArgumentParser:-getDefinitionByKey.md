## std::string getDefinitionByKey(const std::string & key)

The function takes a string with the key whose description you want to return.  

What happens in the function:  
We check if there is such a key in [realArguments](./ArgumentParser:-realArguments).  
* If there is - we return a description of the particular key by calling the function [getDefinition](./Argument:-getDefinition).  
* If there is no such a key - we throw exception describing that such a key hasn't been passed to the program. program, an exception is thrown describing that such a key wasn't passed to the program.  
