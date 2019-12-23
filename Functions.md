# The basics
Functions can be used to reuse logic without having to copy and paste the same code over and over.
A basic example of a function is as follows:

```
fn SomeFunction () {
    print("Hello world!")
}

SomeFunction()

->"Hello world"
```

Functions can also have any number of parameters. A functions with parameters is written as such:

```
fn SomeFunction (someParameter, anotherParameter) {
    print(someParameter)
    print(anotherParameter)
}

SomeFunction(1,2)

->1
->2
```

Parameters can also have default values:

```
fn SomeFunction (someParameter = 1) {
    print(someParameter)
}

SomeFunction()

->1
```

When calling a function it's not necessary to fill in all parameters with arguments.

# Lambdas
Lambda notations are a more expressive way of writing functions. These notations return a new function but do not automatically assign them to an identifier as a normal function does. 

```
SomeFunction = () => {
    print("Hello world!")
}

SomeFunction()

->"Hello world"
```

Lambdas also allow single expression bodies. In this case, the function will return the outcome of that expression.

```
GiveTwo = () => 2

GiveTwo()

->2
```

Parameters for lambda functions work the same as those of normal functions, but they also allow you to omit using parentheses when only using one parameter.

```
MultipleParameters = (a,b) => a + b
SingleParameter = (a) => a
SingleParameter2 = a => a

MultipleParameters(1,2)
SingleParameter(3)
SingleParameter2(3)

->3
->3
->3
```

## Currying
Lambda functions allow for currying. The inner lambda functions will have access to the same values of that of the outer function's parameters. Function currying can be useful to manipulate contents in arrays.

```
CurryAdd = a => b => a + b

CurryAdd(1)(2)

->3

```
