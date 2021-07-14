## uint numberOfRequiredKeys  

When filling the [possibleArguments](./ArgumentParser:-possibleArguments) vector, we will increment the counter with the number of keys that are mandatory for program execution, so that later, in the parseArgs function, we can determine whether all mandatory keys have been used  

After executing function [parseArgs](./ArgumentParser:-parseArgs) we check the number of required parameters that we received from the user and if it does not match the value of `numberOfRequiredKeys` variable then an exception is thrown.
