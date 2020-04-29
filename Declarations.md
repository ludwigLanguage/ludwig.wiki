# Declarations
Declarations are used to assign variable names to various values. They use the following syntax:
```
<variable_name> = <value>
```
#### Examples
```
a = 10
b = 100
c = a + b
```
## Declarations as Expressions
Ludwig is an expression oriented programming language. This means that every thing written down returns a value, including declarations. Declarations return the value of the right hand expression.
```
x = y = 10
println(x, y) #Prints out "10 10"
```
## Rules:
There are no type restrictions, on variables; once a variable is declared you can change it's type or value to what ever you want. The truth is, the only rule there is, is this: There are no rules!
#### Examples
```
a = 10
a = "Purple Elephant"
b = 1000
```