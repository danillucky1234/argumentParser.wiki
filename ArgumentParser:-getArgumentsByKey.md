## std::vector\<std::string> getArgumentsByKey(const std::string & key)

The function takes a string with the key whose arguments we need to return.  

The function returns a vector of strings - the arguments that the user passed to this key.  

What this function does:  
* First, we check if such a parameter was passed to the program. If it was not - throw an exception, if it was passed:  
	* We check if the given key has arguments, if it should have any at all. Are nargs > 0? If no - throw exception saying that such key must not take any parameters.  
* If everything is ok - call function [getArguments](./Argument:-getArguments) on the particular key.  
