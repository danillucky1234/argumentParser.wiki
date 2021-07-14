## virtual const char\* what() const noexcept override

We virtually override the function from the parent `std::exception` class, in which we simply return [message](./Exception:-message) with the error.
