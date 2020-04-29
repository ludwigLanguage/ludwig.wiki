# Blocks
Blocks are groups of multiple expressions that return the value of the last expression evaluated. There are two primary types of blocks. Scoped blocks are notated using curly brackets `{...}` and un-scoped blocks are notated using do-end notation `do...end`. Scoped blocks do not effect any values outside of the block. Un-scoped blocks, however, do.

## Scoped Blocks
These are written using curly brackets
```
{ <expression>; ... }
```
Although scoped blocks can access values created before the block begins, new values created are deleted once the block closes, and values changed revert back to their values outside of the block once the block closes.
#### Examples
```
hundred = 100
ten = {
   ninety = 90
   hundred - ninety
}

some_number = 32
nothing = {
    some_number = 11
    another_number = 12

    println(some_number) #Prints out 11
    nil
}

println(some_number) # Prints out 32
println(another_number) #Raises error, no such value as 'another_number'
```

## Un-Scoped Blocks
Un-Scoped blocks are written using do..end notation
```
do <expression> ... end
```
Un-scoped blocks return the last expression evaluated. Unlike scoped blocks, they do effect values created before the block begins, and any values created inside the block remain present after the block closes
#### Examples
```
hundred = 100
ten = do
   ninety = 90
   hundred - ninety
end

some_number = 32
nothing = do
    some_number = 11
    another_number = 12

    println(some_number) #Prints out 11
    nil
end

println(some_number) # Prints out 11
println(another_number) #Prints out 12
```