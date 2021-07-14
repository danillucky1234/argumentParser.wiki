## uint getIndexFromVectorInWhichSearchKey(const std::vector\<Argument> & args, const std::string & key)  

This function takes a vector with arguments as well as the key to be found.  

The returned value is the index where the desired key lies (if there is one). If there is no key in the given vector - we return "-1".  

What the function does:  
We go through all the elements of the vector, take each object of the Argument class, get a vector of possible key names from it [keyVariations](./Argument:-keyVariations) by using the [getKeyVariations](./Argument:-getKeyVariations) function.  
Then we compare each variation of the key name with the passed `key` parameter and if we find a match, we return the index from the Argume object vector nt. If we went through all the elements and didn't find such a key - we return value '-1'.  
