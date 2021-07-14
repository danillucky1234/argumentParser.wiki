### Constructor with possible arguments
Function declaration:  
##### Argument(const std::vector\<std::string> & keys, const std::string & definition, const bool & isRequiredKey, const unsigned int & nargs, const std::vector\<std::string> & arguments)

Let's break down each parameter and what happens in this constructor.  
1. `const std::vector<std::string> & keys`  
As the first parameter, we take a vector from a variation of the key name. Since a vector can be large and memory-consuming, it can take quite a long time to pass it. That's why we pass it by reference, as it's many times faster.  
By the way, all our parameters will be passed by reference, not by value. We also specify const to let the compiler know that we won't so the compiler knows that we won't change this argument and hence the transfer will go faster.  
In the constructor we initialize our [keyVariations](./Argument:-keyVariations) field with all the values from the keys vector  
2. `const std::string & definition`  
Here we take the definition parameter and initialize the [definition](./Argument:-definition) field in the class object.  
3. `const bool & isRequiredKey`  
We take a boolean value - whether this key is required or not. The [isRequiredKey](./Argument:-isRequiredKey) field is initialized in the constructor  
4. `const unsigned int & nargs`  
By const reference we take the number of arguments the key can accept.  
5. `const std::vector<std::string> & arguments`  
The last parameter is a vector of arguments. This vector has two ways to use it:  
	- Suppose you (the programmer) have a key that can only accept certain parameters. That is, not some number or string, but a string from some list of options.  
	- When class [ArgumentParser](./ArgumentParser) takes values from argc, argv, it writes arguments to the key in this field.  
