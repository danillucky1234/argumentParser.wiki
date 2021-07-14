## void addArgument(const Argument & arg)

This parameter takes a reference to an object of class Argument and adds the object to the [possibleArguments](./ArgumentParser:-possibleArguments) vector for further use. This function also counts the mandatory parameters (incrementing the [numberOfRequiredKeys](./ArgumentPars er:-numberOfrequiredKeys)).  
What happens in the function:  
* First we try to check if we added such a key, if yes - we throw an exception, if no - we add a new object to the vector.  
* Then we check if the given key is required, if it is - we increment the value of variable [numberOfRequiredKeys](./ArgumentParser:-numberOfrequire dKeys).  

The function may throw an exception if we try to add two of the same key - the function will throw an exception describing the problem  
