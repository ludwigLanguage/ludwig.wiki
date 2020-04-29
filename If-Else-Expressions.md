Just as any other construct in Ludwig, if-else expressions return a value. In the case of if-else expressions, they return the value evaluated by the branch that is evaluated. The syntax for if-else expressions is as such:
```
if <expression_that_yields_a_boolean> <expression> else <expression>
```
Example:
```
a = 10
five =
    if a == 10
        5
    else
        8
println(five) #Prints out 5
```
Because `a` is equal to `10`, the if-else expression returns the `5`. If we had chosen a boolean yielding expression that evaluated to `false` rather than `true`, the if-else expression would have returned the value of the `else` branch rather than the `if` branch.
Example:
```
a = 10
eight =
    if a != 10
        5
    else
        8
println(eight) #Prints out 8
```