Structures are used to create objects within Ludwig. The syntax for structures are as follows:
```
struct <expression>
```
When a struct is initialized into an object, the expression is evaluated, and any values created within the expression will be added to the object. To access those values we use dot notation.
```
animal = struct {
    name = "dog"
}

myDog = animal()
println(myDog.name)
```
## The `__init__` function & the `self` identifier
Much like python, we can include an initialization function, and pass arguments to it when we initialize the structure into an object. Furthermore, we can access the object's values within the object's methods using the `self` identifier. However, unlike python, we do not need to make 'self' the first argument of the method.
```
animal = struct {
    __init__ = func(species, name, age) {
        self.species = species
        self.name = name
        self.age = age
    } 

    printInfo = func() {
        println(self.name, "is a", self.species, "aged", self.age)
    }
}

myDog = animal("dog", "Hugo", 7)
myDog.printInfo()
```
## Inheritance (Or the lack thereof)
Unlike other object-oriented programming languages, Ludwig does not support inheritance. This decision was made to simplify the usage and implementation of the language. Inheritance may be a feature that is added down the road, but it is  not currently supported, and will likely not ever be supported in the near future.