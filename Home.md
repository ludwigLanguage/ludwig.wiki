### Welcome to the Ludwig wiki!
Your resource for all things Ludwig.

## Overview
The Ludwig language sits at the intersection of expression, and object oriented programming languages, with a hint of functional programming language design. This means that everything written in Ludwig is an expression. This includes `if-else`, `for`, and `while` expressions. This allows an extraordinary amount of power to be squeezed out of a relatively low number of language constructs. <br/><br/>
Another interesting feature of the Ludwig programming language is the type system. On the surface, Ludwig has a very loose type system that is very similar to Python's. However, if the developer chooses too, he or she can enforce a stricter type system using type identifiers and the `type_of()` and `check_type()` built in functions. This allows the developer to have an extraordinary amount of power of how various data types are used by their software.

## Installation
The installation process for Ludwig varies from operating system to operating system. The best option, if you have the go compiler installed, will always be to download the source code and compile it yourself. However, if that is not an option the '/bin' folder of this program's source code contains binaries for different various operating systems. However, these binaries may be a few versions out of date as they cannot be well maintained at this juncture.

#### Windows Self-Compile Install
Open the command prompt as the administrator
```
> chdir C:\Users\<your_username>
> mkdir go
> mkdir go\src
> chdir .\go\src
> git clone https://github.com/ludwigLanguage/ludwig.git
> chdir .\ludwig\src
> go build
> rename .\src.exe ludwig.exe
> mkdir "C:\Program Files\Ludwig"
> move ludwig.exe "C:\Program Files\Ludwig"
> setx path "%path%;C:\Program Files\Ludwig"
```
#### Linux or MacOS Self-Compile Install
```
$ mkdir ~/go
$ mkdir ~/go/src
$ cd ~/go/src
$ git clone https://github.com/ludwigLanguage/ludwig.git
$ cd ludwig/bin
$ bash ./install.sh ##This script compiles and installs ludwig
```

#### Install via binary on Linux
```
$ git clone https://github.com/ludwigLanguage/ludwig.git
$ cd ludwig/bin
$ sudo mv ./ludwig_linux_binary /usr/bin/ludwig
```

#### Install via binary on Windows
To execute the following commands, please open the command prompt as the administrator
```
> chdir C:\Users\<my_username>
> git clone https://github.com/ludwigLanguage/ludwig.git
> chdir ludwig\bin
> mkdir "C:\Program Files\Ludwig"
> move ludwig_windows_binary.exe "C:\Program Files\Ludwig"
> chdir "C:\Program Files\Ludwig"
> rename ludwig_windows_binary.exe ludwig.exe
> setx path "%path%;C:\Program Files\Ludwig"
```

## Examples
Basic "Hello, World" program
```
println("Hello, World!")
```
More advanced greeter program
```
mkGreeter = func(prefix) {
    func(suffix) {
        println(prefix, suffix)
    }
}
sayHello = mkGreeter("Hello")
name = read("Enter your name:", "\n")
sayHello(name)
```
Type identifiers example
```
flex_add = func(x, y)
    x + y

add = func(x, y) {
    check_type(_num, x)
    check_type(_num, x)

    x + y
}

flex_add("Hello, ", "World") #No error
flex_add(1, 2) #No error

add(1, 2) #No Error
add("Hello, ", "World") #TypeError
```

NOTE: This wiki is still in its early phases, pages will be added as the language expands.