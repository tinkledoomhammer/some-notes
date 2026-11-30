# Best Practices
## Applying oo principles in godot
### How scripts work in the engine
* engine provides built-in classes like Node. These can be extended with scripts to create derived types
* scripts are not classes. they are resources that "tell the engine a sequence of initializations to perform on one of the engine's built-in classes."
* Internal classes have methods that register a class's data with a ClassDB. It provides runtime access to class information. 
	* contains info about classes such as properties, methods, constants, and signals
	* attaching a script to an object extends the methods, properties, and signals available in the ClassDB
	
### Scenes
> The behavior of scenes has many similarities to classes, so it makes sense to think of a scene as a class.
* They are: reusable, instantiable, and inheritable
* group of nodes
* similar to creating nodes and adding them with `add_child()`

Scenes often have a scripted root nodes. 
The contents of a scene helps define
* what nodes are available to the script
* how they are organized
* how they are initialized
* what signal connections they offer

**Scene instances are objects**
** The scene is always an extensio of the script attached to its root node

## Scene organization
** Design scenes with minimal dependencies **
* Try to inject dependencies where possible
```python
# 3 ways to inject dependencies to children
#1 Connect to a signal (child->parent action)
#parent
$Child.signal_name.connect(method_on_parent)
#child signal_name.emit() # triggers behavior

#2 Call a method
#paren
$Child.method_name = "do"
#Child
call(method_name) # call the method that the parent specified
# requires that the child owns the method(?)

#3 Initialize a Callable property
#parent
$child.func_propety = object.method
#child
func_property.call()

#4 Initialoze a node or other object reeference
#parent
$child.target=self
#child
print(target) #print the specified node

#5 Initialize a NodePath
#parent
#Child.target_path = ".."
#Child
get_node(target_path) #use parent-specified node path
```

Sibling dependencies should be injected by the parent

> Written with [StackEdit](https://stackedit.io/).
<!--stackedit_data:
eyJoaXN0b3J5IjpbMTg1MTQ1MTI2Nl19
-->