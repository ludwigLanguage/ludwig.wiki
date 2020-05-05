They syntax for functions is as follows:
```
func (<arg>, ... ) <expression>
```
## Function Anonymity
You may have noticed that there is no place in the function declaration to name your function as there would be in many other languages. This is because all functions in Ludwig are anonymous. In order to give a name to your function you must use declarations like so: 
```
add = func(x, y)
    x + y
```
## Calling functions
To call a function you simply have the function, or an identifier that refers to you function, followed by parentheses containing the arguments.
```
add(1, 2) ## Returns 3
```
If you want to call an anonymous function that you have not bound to an identifier, you must surround your function in parentheses like so:
```
(func(x, y) x + y)(1, 2) #Returns 3
```
This is due to the way the interpreter parses the statement, if we omitted the parentheses around the above function, the interpreter would think we are calling `y(1, 2)`.
```
func(x, y) x + y(1, 2) ## The interpreter does not know if you are referring to y as a function or the entire function 
```
This behavior extends to the use of blocks in functions. If the function is anonymous, and it uses a block, you must still use parentheses like so:
```
(func(x, y) {
    x + y
})(1, 2)
```
## Tail Recursion
You can use recursion in you function by calling the `recurse()` function inside your function body.
```
foreverHello = func() {
    println("Hello")
    recurse()
}
foreverHello() ## Infinite loop
```
## Functions as values
Because all function are anonymous, and expressions, you can return a function from another function just as you might return any other value.
```
mkGreeting = func(greeting)
    func(name) println(greeting, name)

sayHello = mkGreeting("Hello")
sayHello("World") ## Prints out "Hello World"
```
In the previous example, the `mkGreeting` function returned another function that we assigned to the identifier `sayHello`. We then called the `sayHello` function with `"Hello"` as the argument. That resulted in the printing of `"Hello World"`

## Functions and Scope
The rule surrounding functions and scope is simple. All functions are executed in their own scope, regardless of whether or not you use a `{...}` block or a `do...end` block. Function scopes will also contain values defined before the function was declared.
```
a = 10
addTen = func(x) a + x

a = 100
y = 2
addTen(y) #Returns 12
```