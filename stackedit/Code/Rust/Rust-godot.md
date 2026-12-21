# Godot-rust
# 1 Intro
https://godot-rust.github.io/book/
https://godot-rust.github.io/book/index.html
`godot-rust`
: The projet covered in these notes, including bindings for gd3 and 4

`GDExtension`
: C API provided by Godot4

`GDNative`
: C API provided by Godot 3

`gdext`
: The rust binding for GDExtension (Godot4) what this book focuses (and these notes) focuses on

`gdnative`
: the rust bindings for GDNative (godot3) 

extension
: a dynamic C library developed in any language. These use the GDExtension API and can be loaded by Godot 4


The API docs: https://godot-rust.github.io/docs/gdext/master/godot/


## 2.1 Setup
https://godot-rust.github.io/book/intro/setup.html

* environment variable 

`GODOT4_BIN`
: `C:\Godot\Godot_v4.4-stable_win64\Godot_v4.4-stable_win64.exe`
* or it could be added to `PATH`

* LLVM
	* Required for older versions
	* still required to use `api-custom` feature
	* fore more info see https://godot-rust.github.io/book/toolchain/godot-version.html

## 2.2 Hello World
```
📂 project_dir
│
├── 📂 .git
│
├── 📂 godot
│   ├── 📂 .godot
│   ├── 📄 HelloWorld.gdextension
│   └── 📄 project.godot
│
└── 📂 rust
    ├── 📄 Cargo.toml
    ├── 📂 src
    │   └── 📄 lib.rs
    └── 📂 target
        └── 📂 debug
```

Create the `rust` folder and `Cargo.toml` file:
`cargo new "rust" --lib`

--------

`HelloWorld.gdextension` - in the godot project folder
```ini
[configuration]
entry_symbol = "gdext_rust_init"
compatibility_minimum = 4.1
reloadable = true

[libraries]
linux.debug.x86_64 =     "res://../rust/target/debug/lib/rust_project.so"
linux.release.x86_64 =   "res://../rust/target/release/lib/rust_project.so"
windows.debug.x86_64 =   "res://../rust/target/debug/rust_project.dll"
windows.release.x86_64 = "res://../rust/target/release/rust_project.dll"
macos.debug =            "res://../rust/target/debug/lib/rust_project.dylib"
macos.release =          "res://../rust/target/release/lib/rust_project.dylib"
macos.debug.arm64 =      "res://../rust/target/debug/lib/rust_project.dylib"
macos.release.arm64 =    "res://../rust/target/release/lib/rust_project.dylib"
```

--------

`cargo.toml`
```ini
[package]
name = "rust_project"
version = "0.1.0"
edition = "2024"
[lib]
crate-type = ["cdylib"]
[dependencies]
godot = "0.2.4"
```

--------------

`rust/src/lib.rs`
```rust
use godot::prelude::*;

use godot::classes::Sprite2D;
use godot::classes::ISprite2D;


struct MyExtension;

#[gdextension]
unsafe impl ExtensionLibrary for MyExtension {}

#[derive(GodotClass)]
#[class(base=Sprite2D)]
struct Player{
    speed: f64,
    angular_speed: f64,
    base: Base<Sprite2D>

}

#[godot_api]
impl ISprite2D for Player{
    fn init(base: Base<Sprite2D>) -> Self{
        godot_print!("Hello, world!");
        Self { speed: 400.0,
            angular_speed: std::f64::consts::PI,
            base,
        }
    }

    fn physics_process(&mut self, delta: f64){
        let radians = (self.angular_speed * delta) as f32;
        self.base_mut().rotate(radians);

        let rotation = self.base().get_rotation();
        let velocity = Vector2::UP.rotated(rotation) * self.speed as f32;
        self.base_mut().translate(velocity * delta as f32);
    }
}

#[godot_api]
impl Player{
    #[func]
    fn increase_speed(&mut self, amount: f64){
        self.speed+=amount;
        self.base_mut().emit_signal("Speed_increased", &[]);
    }

    #[signal]
    fn speed_increased();
}
```
--------------

`cargo add godot`
: Adds the libraries for gdext

`cargo build`
: The first run took about 5 minutes, and was mostly building dependencies

### `.gdextension` file
Tells godot how to load the compiled extension

#### The `[configuration]` section
`entry_symbol`
: the entry point
* must be `"gdext_rust_init"` -- this can be configured

`compatibility_minimum`
: minimum godot version required by teh extension

`reloadable`
: if `true` then the extension will reload when the editor window loses and regains focus
* see https://github.com/godotengine/godot/pull/80284

#### The `[libraries]` section
: contains the path to the binary files
* in `os.dist.arch = "res://..."` format
* see [GDExtension Docs](https://docs.godotengine.org/en/stable/tutorials/scripting/gdextension/gdextension_cpp_example.html#using-the-gdextension-module) for allowed keys
* At a minimum the current os in debug mode must be specified

### Troubleshooting first-time setup
* run `cargo build`
* does `Cargo.toml` have `crate-type = ["cdylib"]`
* in `my-extension.gdextension` must have `entry_symbol= "gdext_rust_init"`
* check paths in `my-extension.gdextension`
	* paths must be relative to `project.godot` and use `res://...`
* is an entry point established in the rust project (see below)
* are the versions of gdext and godot compatible
* Try clearing the godot cache in the `.godot` folder. 
	* leave the `extension_list.cfg`
* if `api-custom` is used:
	* godot must be in `PATH` env var as `godot4` (not sure what that means)
	* or an env var anmed `GODOT4_BIN` that points to the godot executable
* verify the directory structure
	* there must be a usable library file i.e. `rust/target/debug/my_extension.dll`
* 

### lib.rs details

#### Entry point
```rust
use godot::prelude::*;
struct MyExtension;

#[gdextension]
unsafe impl ExtensionLibrary for MyExtension {}
```
* `godot::prelude::*` has the most common symbols that will be used by gdextensions
* `struct MyExtension;` just a tag type, can be named whatever
* `impl ExtensionLibrary` - must be marked with the `#[gdextension]` attribute
	* will declare the entry point, proc-macros handle the details

#### Rust class
Declared like 
```rust
use godot::prelude::*;
use godot::classes::Sprite2D;

#[derve(GodotClass)]
#[class(base=Sprite2D)]
struct Player {
	...
	base : Base<Sprite2D>,
}
```
* the `godot::prelude` has the most used symbols
	* `godot::engine` has some less-frequently used classes
* `#[derive]` attribute registers the class with the game engine
	* https://godot-rust.github.io/docs/gdext/master/godot/register/derive.GodotClass.html for details
* the `[#class]` attribute is optional and configures how the class is registered. If no `base` is specified then `RefCounted` will be used by default
* the `Base<T>` type allows the base object to be accessed via `self.base()` and `self.base_mut()`
	* This is a composition relationship
	* `T` must match the declared base class
	* the name can be whatever but `base` is a common convention
	* If the field is not declared, then the base object cannot be accessed via `self`

#### Method Declaration
the `init` method corresponds to GDScript's `_init()` function
```rust
use godot::classes::ISprite2D;
#[godot_api]
impl ISprite2D for Player {
	fn init(base: Base<Sprite2D) -> self {
		godot_print!("Hello, world!");
		Self{speed:4000,  ... , base}
	}
}
```
* `#[godot_api]` attribute exposes the methos to godot.
	* It is required. Not including it will produce a compilation error
* `impl ISprite2D` 
	* Each engine class has a corresponding interface of the form I{ClassName}
	* these interfaces come with virtual functions for that class as well as general-purpose functions like `init` and `to_string`
	* the trait has no required methods
* `init` constructor is an associated function (static method) that takes the base instance and returns a constructed instance of `self`
	* base is usually forwarded while other values are initialized

`process` and `physics_process` methods work like `_process` etc
```rust
// continuing the above impl block
	fn physics_process(&mut self, delta: f64){
		...
	}
```
* explicit method calls are required in situations where properties are used in gdscript
* use `self.base()` or `self.base_mut()` instead of just `self.base` to access base class methods

#### Custom rust api 

```rust
#[godot_api]
impl Player {
    #[func]
    fn increase_speed(&mut self, amount: f64) {
        self.speed += amount;
        self.base_mut().emit_signal("speed_increased", &[]);
    }

    #[signal]
    fn speed_increased();
}
```
* `#[godot_api]` is required before the `impl` block for gdext to register the functions with Godot
* `#[func]` prefixes public methods
* `#[signal]` prefixes a function that will be used for a signal
	* can be emitted with `base_mut().emit_signal("signal_name",...);`
* API attributes often follow GDScript keywords: `class` `func` `signal` `export` `var`

# 3 Using the godot API
https://godot-rust.github.io/book/godot-api/index.html
Chapter 4 [Registering Rust symbols](https://godot-rust.github.io/book/register/index.html) will go into details about registering symbols

## 3.1 Built -in types
* Found in `godot::builtin`
* many are also in `godot::prelude`
* They map one-one with the GDScript names in most cases

### List of Types

* Simple Types
	* `bool`
	* `int` -> `i64`
	* `float` -> f64
	* `real` -> `real` (either `f32` or `f64`) i.e. `real!(3.14159)`
* Composite types
	* `Variant` (includes implicit)
	* Strings:
		* `String` -> `GString` i.e. `"a string"` or `GString::from("a string")`
		* `StringName` -> can use string literals. but its expensive
		* `NodePath` 
	* Ref-counted containers:
		* `Array` -> `Array<Variant>` i.e. `varray![1, "Two",3]`
		*  `Array[T]` -> `Array<T>` i.e. `array![1,2,3]`
		* `Dictionary` i.e. `dict!{"key": "value"}`
	* Packed arrays: `Packed*Array` where `*` can be:
		* `Byte`, `Int32`, `Int64`, `Float32`, `Float64`, `Vector2`...`Vector4`, `Color`, `String`
	* Functional: `Callable`, `Signal`
* Geometric types
	* Vectors : `2`,`3`, and `4` and their `i` variations
	* Bounding Boxes: `Rect2`, `Rect2i`, `AABB`-?`Aabb`
	* Matricies: `Transform2D`, `Transform3D`, `Basis`, `Projection`
	* Rotation: `Quaternion`
	* Geometric objects: `Plane`
* Miscellaneious
	* `Color`
	* `RID` (resource id)
	
### Binding to rust

GDScript | Rust | Example
--|--|--
`int` | `i64` | `-123`
`float` | `f64` | `3.14`
`String` | `GString` | "some String"
`StringName` | `StringName` | "My Class"
`NodePath` | `NodePath` | "Nodes/MyNode"
`Array[T]` | `Array<T>` | `array![1, 2, 3]`
`Array` | `VariantArray` | `varray![1, "two", true]`
or `Array[Variant]` | or `Array<Variant>` | 
`Dictionary` | `Dictionary` | `vdict!{"key": "value"}`
`Object` | `GD<Object>` | `Object::new_alloc()`
`SomeClass` | `Gd<SomeClass>` | `Resource::new_gd()`
(nullable) `SomeClass` | `Option<Gd<SomeClass>>`| `None`
`Variant` | Variant | `Variant::nil()`
`AABB` | `Aabb` | `Aabb::new(pos,size)`

* Godot does not support nullability yet
* `GString` `StringName` and `NodePath` can be passed in as string literals
	* to assign values use i.e. `GString::from("string")` or `"string"`
	* Constructing `StringName` from `&str` or `String` is expensive
		* C-string literals i.e. `c"hello"` is faster but holds on to memory until shutdown

### String Types

Godot APIs will accept references of the desired type, i.e. `&GString` or rust string types (`&str`, `&String`).
To pass one Godot type where another is desired, use `.arg()` i.e.
```rust
// Label::set_text() takse impl AsArg<Gstring>

let string_name = StringName::From("my other text");
let gstring = GString::From("Third text");
let lastString = String::From("last text");
label.set_text("my text");
label.set_text(string_name.arg());
label.set_text(&gstring);
label.set_text(&lastString);
```

Outside of argument contexts, `From`  in is implemented 
 **in particular,  c-string literals i.e. `c"string"` can be cast to `StringName` **

### Arrays and Dictionaries
`Array<T>` is the generic collection
`VariantArray` is an alias for `Array<Variant>`
`Dictionary` is only supported where both key and value are `Variant`s
Three macros are provided to construct these collections
```rust
let a = array![1,2,3]; // Array<i64>
let b = varray!]1,"two",3]; // Array<Variant>
let c = vdict!["key": "value"};//Dictionary
```
** Both are ref-counted** so `.clone()` will create another reference, not a copy
`[]` operator is absent (**NO** `Index` or `IndexMut` traits)
* `.at()` is provided instead, 
* `.at()` returns by value
* panics
* `.get()` returns an `Option`
* `.set()` assigns a value
```rust
let c = vdict!{
	"str": "hello",
	"int": 42,
}
assert_eq!(c.len(),2);
assert_eq(c.get("int"), Some(42.to_variant()));
let mut d = c.c.clone();
d.insert("float", 3.14);
assert!(c.contains_key("float")); // original dict is modified

`.iter_shared()` works much like `.iter()` but does not give unique access
```

### Packed Arrays
`Packed*Array` i.e `PakcedByteArray` or `PackedVector3Array`
```rust
let bytes = PackedByteArray::from(&[0x0A, 0x0B, 0x0C]);
let ints = PackedInt32Array::fromm(&[1,2,3]);
ints[1] = 5;
let bytes_slice : &[u8] = b.as_slice();
let ints_slice: &mut[i32] = i.as_mut_slice();
let part: PackedByteArray = bytes.subarray(1,3);
assert_eq!(part.as_slice(), &[0x0B, 0x0c]);
```
** Packed Arrays are copy-on-write ** (cow)
* will be coppied only and completely once mutated


## 3.2 Objects
## 3.3 Calling functions
# 4 Registering Rust Symbols
## 4.1 Classes
## 4.2 Functions
## 4.3 Constructors
## 4.4 Properties
## 4.5 Signals
## 4.6 Constants
## 4.7 Script-Virtual Functions

# 5 Toolchain
# 6 Recipes
# 7 Ecosystem
# 8 Contributing
# 9 Migration

> Written with [StackEdit](https://stackedit.io/).
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTE2NTEzOTYwNjUsLTU0MDQ3NDMwOSwtMT
A0MjEzNTEyNSwtODExNzQ4NDgzLC0yMTMwNDk4MTUzLC0xNzU1
MzA0ODQzLC0xMTI0NjEzMTYwLDY3NDI1Mzg4MCwtODgwNTAzNz
YxLC0yMDU0NjIwMzM0LC0xMjkzNjkzMDA5LC0xODYwMDkzMTEy
LC03MzMxODI3NjUsLTEzOTMxNzc4ODAsLTE3MTEyMDA1MzNdfQ
==
-->