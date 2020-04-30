## For Loops
For loops are used in Ludwig for looping over lists. The syntax for these loops looks like this:
```
for <identifier>, <identifier> in <list> <expression>
```
When a loop is called, the current index number we are looking at is assigned to the first identifier, while the index value is assigned to the second identifier. Then, the expression following the list is executed. Example:
```
## This code prints out all the names in this list and the index associated with them ##
########################################################################################
names = ["John", "Jim", "Jake", "Jack", "Jill", "Jennie"]

for number, name in names
    println(number, name)

#######################################################################################
```
#### For Loops as expressions
Just like any other construct in Ludwig, for-loops are expressions. They return a list containing all the different evaluations of the expression that occurred. Example:
```
numbers = [1, 2, 3]

index_number_list =
    for index_number, value in numbers 
        [index_number, value] ## This expression is evaluated, and added to the return list

println(index_number_list) ## Prints out [[0, 1], [1, 2], [2, 3]]
```

## While Loop
While loops execute an expression if a given conditional is true, and then continues to execute it over and over until the given condition is false. The syntax for while loops looks like this:
```
while <conditional> <expression>
```
The following example prints out the value of 'a' until it goes over 10.
```
a = 0
while a < 10 {
    println(a)
    a = a + 1
}
```
#### While Loops as Expressions
Just like for loops, while loops return a list of the evaluated expressions. For Example:
```
a = 0
numsUnder10 =
    while a < 9 {
        a = a + 1
    }

println(numsUnder10) # Prints: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```