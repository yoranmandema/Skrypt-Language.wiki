# Hello world!
Creating a classic Hello World! program in Skrypt is as simple as writing

```print("Hello world!")```

...if you're using the REPL program that is.

# Variables
Variables can be used to store and reuse values and references. A variable can be assigned as follows:

```
someVariable = 1
```

This will create a new variable called 'someVariable' which will be accessible within the current context. (TODO: write things about contexts/scopes)

Variables can also be made as constants, which means they won't be able to be reassigned after being created

```
const someVariable = 1

someVariable = 1 //Error! Can't reassign constant!
```