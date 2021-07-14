## void parseArgs(const int & argc, char ** argv)

This function takes two parameters:  
* The number of arguments passed to the main function  
* Arguments themselves  

The function does not return anything.  

What the function does:  
* Starting with the second argument we start reading and checking.   
	* Is there such an argument in [possibleArguments](./ArgumentParser:-possibleArguments)  
	* If this parameter is mandatory, then increase the counter of real arguments passed to main, which are mandatory  
	* If this key has any arguments, we:  
		* Do a check to see if there are enough arguments in argc.  If not, we throw an exception. If there are enough arguments, we fill in the vector of arguments.  
		* If the programmer originally set some possible arguments, then we do a check to see if the user entered the correct arguments to the key. If wrong - throw an exception. If programmer didn't set possible key arguments then we just write down everything that was passed to the program.   
	* If user entered incorrect value - throw exception with explanation what parameter was entered incorrectly.  
* If at the end of all arguments the number of obligatory parameters is not the same - throw exception explaining that not all parameters were entered. parameters were not entered.  
