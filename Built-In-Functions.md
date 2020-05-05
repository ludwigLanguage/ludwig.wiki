There is a collection of built in functions in Ludwig that are useful tools to use when programming.

## Type Conversion Built Ins
There are two primary built ins that a currently implemented to support type conversions. These are the `num()` function, and the `str()` function.

#### `num()`
This function only accepts a string and converts it to a number. For example:
```
pi = "3.14"
a = "10"

num(pi) # Returns 3.14
num(a) # Returns 10
```

#### `str()`
This function can accept any data type, and convert it into a string. To see what the return value might look like for more advanced data types (ie functions, structs, ect.) use the `println()` builtin, any argument passed into `println()` is first converted into a string using the same process that `str()` uses. As such, the output of `println()` will be identical to the output of the equivalent `str()` call.
```
a = 10
str(10) #Returns "10"

a = true
str(a) # Returns "true"

add = func(x, y)
    x + y

str(add) #Returns func(2)
println(add) #Prints func(2)
```

## I/O Built Ins
For the purposes of I/O, Ludwig currently provides three functions, the `println()`, `print()`, and `read()` functions.

#### `print()`
The print value outputs its arguments to the console. Unlike the `println` function, it does not added a newline to the end of the values. However, like the `println` function, it does insert a space in between every argument.
```
print("Hello", "World") #Prints out `Hello World` with no newline at the end
```

#### `println()`
The `println()` builtin behaves the same way `print` does, however, it adds a '\n' character to the end of the output.
```
println("Hello", "World") #Prints out `Hello World` with a newline at the end
```

#### `read()`
This function reads an input from the standard input until a given character is seen. This special ending character is provided as the second argument to `read()`, and a prompt is provided as the first argument. The `read()` function returns the input as a string.
```
name = read("Hello, what is your name?", "\n")
println(name)

### Example Output ###########################
Hello, what is your name? Joe #Once the user hits the 'return' key, the read function captures the output.
Joe
```

## Miscellaneous Built In Functions
#### `import()`
The `import` function reads in a given file, and then returns an object containing all the values created in that file. For Example:
```
# math.ldg
add = func(x, y); x + y
sub = func(x, y); x - y
pi = 3.14
fib = [1, 1, 2, 3, 5, 8, 13]

# main.ldg
math = import("./math.ldg")
println(math.pi) #Prints 3.14
```
#### `len()`
Returns a number indicating the length of the list or string passed into the function
```
nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 0]
len(nums) #Returns 10

len("Hello") #Returns 5
```
#### `system()`
The `system()` function will return the output of a given shell command. The first argument to system must be a boolean. The following arguments are to all be strings. The strings will be stitched together and executed as a shell command. The boolean indicates whether or not the shell command's output should be printed once the execution of the function is completed.
```
dirs = system(false, "ls", "-a") # Returns the contents of the current directory, but does not let 'ls' print its output
dirs = system(true, "ls", "-a") #Allows ls to print its output
```