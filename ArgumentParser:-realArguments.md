## std::vector\<Argument> realArguments  

A vector of Argument objects, all useful parameters that will be passed to the program will be written in this vector and later we will pull from this vector all arguments, definition, check whether the key was used, etc.

When we call the [parseArgs](./ArgumentParser:-parseArgs) function, we add objects of the Argument class to this vector.
