# Primitive Data Types
There are three primary data types that are common through out all Ludwig programs. These include the `string`, the `number` and the `boolean`. These data types function much the same way that they do in other languages. 
## Strings
This is no `char` construct in the Ludwig language. In fact, as you'll see later, we have cut out a lot of primitive data types that are present in other languages for simplicity's sake. The syntax for a `string` comes in two different forms, in much the same way python strings do. Single quote strings, and double quote strings.
```
"<contents>"
'<contents>'
```
Examples:
```
"Hello, World"
'Hello, World'
```
Despite having a slightly different syntax, these two strings are identical in the eyes of the interpreter. Inside the object environment, they are stored using the same value construct. What this means in simple terms is that, similar to Python, these two expressions produce identical strings.

#### Operators for Strings
There are several operators that are currently supported for use on strings. 
1) The `+` operator concatenates the two strings present on both sides of the operator.
Example: `"Hello, " + "World"` produces `"Hello, World"`
2) The `==` operator tests the equality of two strings. Example: `"Hello" == "Hello"` produces `true`
3) The `!=` operator does the opposite of the `==` operator, it tests for inequality. Example: `"Hello" != "Hello"` produces `false`
4) The `>` operator takes the first letter of the string on the left tests to see if it comes after the first letter of the string on the right in the alphabet. Example: `"Hello" > "World"` produces `false` because "H" comes before, not after "W" in the alphabet.
5) The `<` does the opposite of the `==` operator. It takes the first letter of the string on left in tests it to see if it comes before the first letter of the string on the right. Example: `"Hello" < "World"` produces `true` because "H" comes before "W" in the alphabet.
6) The `>=` operator has a similar function to the `>` operator, except it tests to see if the first letters are also the same. `"Hey" >= "Hello"` produces `true` because the "H" in `"Hey"` is the same as the "H" in `"Hello"`
7) The `<=` operator has a similar function to the `<` operator, except it tests to see if the first letters are also the same.

## Numbers
Unlike other languages, there is not separate data types for different types of numbers. No separate types for unsigned or signed `ints` or `floats`. No separate types for `float64` or `float32`. They are all instead stored is a single data type. The number. For implementation purposes, the number is stored as one of Go's `float64` values. This means that the number will inherit any limitations the `float64` had. There are two ways that a number can be written in Ludwig.
```
<number> 
OR
<number>.<number>
```
Examples:
```
10
12.13
3.14159
```
However, if you chose to write a number with a decimal point that omits any content before the decimal (i.e. `.32`) you will get an error. To write a number that is between "-1" and "1", you must include a zero before the decimal (i.e. `0.32`). 

#### Operators for numbers.
1) `+` adds the two numbers given on either side
2) `-` subtracts the two numbers given on both sides
3) `*` multiplies the two numbers given
4) `/` divides the two numbers given
5) `^` takes the left number to the right power
6) `==` returns `true` if both numbers are equal to each other
7) `!=` returns `false` if both numbers are equal to each other
8) `>` returns `true` if the left-hand number is greater than the number on the right side
9) `<` returns `true` if the left-hand number is smaller than the number on the right
10) `>=` returns `true` if the number on the left is greater than, or equal to, the number on the right.
11) `<=` returns `true` if the number on the left is smaller than, or equal to, the number on the right 

## Booleans
The boolean type can either be `true` or `false`. It is what is returned by expressions that use operators such as `==`, `!=`, `<`, `>`, `>=`, or `<=`. Unlike python, but similar to Go or C, booleans are written lower-case. Examples:
```
true
OR
false
```

#### Operators for Booleans
1) `&&` returns `true` if the left AND the right are true
2) `||` returns `true` if the left OR the right are true
3) `==` returns `true` if the left AND the right are equal to each other
4) `!=` returns `true` if the left AND the right are not equal to each other.

## Nil
The nil type is an empty place holder type. It is similar to `None` in python, or `nil` in Go. It is created by simply writing `nil`.
Example (this hardly seems necessary):
```
nil
```

#### Operators for Nil
1) `==` returns true if both sides are a nil value
2) `!=` returns true if both sides are not nil values
