# Lists
Lists are collections of values. Lists in Ludwig operate in much the same way they do in Python. Any data type can be stored in a list, even a mixture of different types can be stored in the same list. The syntax is also similar to python, using square brackets.
```
[<value>, ... ]
```
#### Examples
```
fib = [1, 1, 2, 3, 5, 8, 13]
println(fib)

things = [3.14, "Dog", nil, false]
println(things)
```

## Slices & Indices 
In order to access the entries of a list, you use a slice notation similar to that of python's.
```
<list>[<index>]
```
#### Examples:
```
things = [3.14, "Dog", nil, false]
things[1] #Returns "Dog"
things[0] #Returns 3.14
things[-1] #Raises 'IndexError'
things[4] #Raises 'IndexError'
```
Furthermore, in order to take a slice of a list you can use the ':' notation. 
```
<list>[<index>:<index>]
OR
<list>[<index>:] #Returns a list including every value from the given index onward
OR 
<list>[:<index>] #Returns a list containing every value up to the index
```

#### Examples 
```
nums = [1, 2, 3, 4, 5, 6]
nums[1:4] #Returns [2, 3, 4, 5]
nums[1:] #Returns [2, 3, 4, 5, 6]
nums[:4] #Returns [1, 2, 3, 4, 5]
```

## Operators
There is only one operator currently defined for lists
1) `+` concatenates the list on the left with the list on the right.