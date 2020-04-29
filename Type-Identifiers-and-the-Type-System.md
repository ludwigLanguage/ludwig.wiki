# Type Identifiers
Type identifiers are used in Ludwig to enforce any typing restrictions programmers might want to enforce using two built in functions. These functions are the `type_of()` built in, which returns the type identifier associated with the value passed to the function, and `check_type()` built in which checks a value against a given type identifier and raises an error if they do not match. The beauty of using this type of type system is that it allows developers to choose how restricted they want their typing to be, or if they want a function to accept more than one type.

## Available Type Identifiers
There is a collection of type identifiers associated with each type of value
1) `_num` is associated with numbers
2) `_str`is associated with strings
3) `_bool`is associated with bools
4) `_nil` is associated with nil values
5) `_func` is associated with functions
6) `_struct` is associated with un-initialized structures
7) `_object` is associated with objects (initialized structures)
8) `_type` is associated with type identifiers themselves.
9) `_builtin` is the type identifier associated with built in functions

## `type_of()` built in function
The `type_of()` built in function returns the type identifier associated with the with the value passed into it. It only accepts one argument and may be used like this:
```
pi = 3.14159
pi_type = type_of(pi) # Returns the _num type identifier

hello = "Hello, World"
hello_type = type_of(hello) # Returns the _str type identifier
``` 

## Operators available for type identifiers
1) `==` returns a boolean indicating whether or not the left type identifier matches the right type identifier
2) `!=` returns a boolean indicating whether or not the left type identifier does not match the right type identifier
Examples:
```
_num == _num #returns true
_num == _str #returns false

_num != _num #returns false
_num != _str #returns true
```

## `check_type()` builtin function
The `check_type()` function takes in a type identifier for the first argument, and a value for the second. If the type identifier does not match does not match the one associated with the value, it exits with a `TypeError`

Example:
```
value = 10
check_type(_num, value) #does nothing because the type identifier matches the one associated with the value
check_type(_str, value) #causes an error because the type identifier does not `_num` which is associated with the value
```

These functions allow the developer to enforce as strict of a type system as they wish. For example you can opt to have a flexible rendition of a function, or a non flexible rendition.
```
flex_add = func(x, y)
    x + y

println(flex_add(1, 2), flex_add("Hello, ", "World")

num_add = func(x, y) {
    check_type(_num, x)
    check_type(_num, y)

    x + y
}

println(num_add(1, 2)) #No error
println(num_add("Hello, ", "World") #Error is raised because we passed in strings not numbers
```