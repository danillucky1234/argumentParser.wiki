## Exception class constructor
The default constructor are in the private section, that means that we can't create an instance without message, which can help us to get know what part of code went wrong.  
So we have constructor with one parameter:  
`Exception(const std::string & msg)`  

Constructor takes string with explanation what went wrong and initialize the [message](./Exception:-message) field.  
