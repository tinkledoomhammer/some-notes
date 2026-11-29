# Best Practices
## Applying oo principles in godot
### How scripts work in the engine
* engine provides built-in classes like Node. These can be extended with scripts to create derived types
* scripts are not classes. they are resources that "tell the engine a sequence of initializations to perform on one of the engine's built-in classes."
* Internal classes have methods that register a class's data with a ClassDB. It provides runtime access to class information. It contins information about classes like
	* properties, methods, constant


> Written with [StackEdit](https://stackedit.io/).
<!--stackedit_data:
eyJoaXN0b3J5IjpbMTUyMjE4MjQzNF19
-->