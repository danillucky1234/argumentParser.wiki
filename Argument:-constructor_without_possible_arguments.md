### Constructor without possible arguments
Function declaration:  
##### Argument(const std::vector\<std::string> & keys, const std::string & definition, const bool & isRequiredKey, const unsigned int & nargs = 0)

This constructor is very similar to the constructor with possible arguments, so let's ignore the same parameters
1. `const std::vector<std::string> & keys`  
In the constructor we initialize our [keyVariations](./Argument:-keyVariations) field with all the values from the keys vector  
2. `const std::string & definition`  
Here we take the definition parameter and initialize the [definition](./Argument:-definition) field in the class object.  
3. `const bool & isRequiredKey`  
We take a boolean value - whether this key is required or not. The [isRequiredKey](./Argument:-isRequiredKey) field is initialized in the constructor  
4. `const unsigned int & nargs = 0`  
And here is the very difference from the constructor with arguments. In this constructor, we have an argument with a default value, so we have the option of not specifying a vector with arguments or the number of parameters.  
If nothing is passed to this parameter, it means that the key must not accept any arguments. If this constructor is called and this parameter has been passed, our key can have nargs of different parameters  

This constructor may throw an exception if the programmer forgets to add a name to the keys (at least one) and passes an empty vector to  constructor  
