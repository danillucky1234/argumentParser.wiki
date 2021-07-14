- [Home](./Home)
	* [Help](./Help)
	* [Compiling](./Compiling)
- [Argument class](./Argument)
	* Functions:
		* [getDefinition](./Argument:-getDefinition)
		* [getArguments](./Argument:-getArguments)
		* [getNargs](./Argument:-getNargs)
		* [isThisKeyRequired](./Argument:-isThisKeyRequired)
		* [getKeyVariations](./Argument:-getKeyVariations)
	* Constructors:
		* [With possible arguments](./Argument:-constructor_with_possible_arguments)
		* [Without possible arguments](./Argument:-constructor_without_possible_arguments)
	* Fields:
		* [keyVariations](./Argument:-keyVariations)
		* [definition](./Argument:-definition)
		* [isRequiredKey](./Argument:-isRequiredKey)
		* [nargs](./Argument:-nargs)
- [ArgumentParser class](./ArgumentParser)
	* Functions:
		* Public:
			* [addArgument](./ArgumentParser:-addArgument)
			* [parseArgs](./ArgumentParser:-parseArgs)
			* [getArgumentsByKey](./ArgumentParser:-getArgumentsByKey)
			* [getDefinitionByKey](./ArgumentParser:-getDefinitionByKey)
			* [isUsedTheKey](./ArgumentParser:-isUsedTheKey)
		* Private:
			* [getIndexFromVectorInWhichSearchKey](./ArgumentParser:-getIndexFromVectorInWhichSearchKey)
	* Constructor:
		* [Without parameters](./ArgumentParser:-constructor)
	* Fields:
		* [possibleArguments](./ArgumentParser:-possibleArguments)
		* [numberOfRequiredKeys](./ArgumentParser:-numberOfRequiredKeys)
		* [realArguments](./ArgumentParser:-realArguments)
- [Exception class](./Exception)
	* Functions:
		* [what](./Exception:-what)
	* Constructor:
		* [With one parameter](./Exception:-constructor)
	* Field:
		* [message](./Exception:-message)
