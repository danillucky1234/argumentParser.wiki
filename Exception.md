## Exception class  

Since we need to somehow notify the user and the programmer that something has gone wrong, we need to throw an exception. That's what the Exception class was written for. And since it inherits from the `std::exception` class, you can catch an error in the try-catch block like this:  
```C++
try
{
	anyFunctionThatCanThrowAnException();
}
catch (const std::exception & ex)
{
	std::cout << ex.what << '\n';
}
```  

This class has only one field - the string with the error message.  

To pass an error message to the Exception class there is a [constructor with parameter](./Exception:-constructor)  
