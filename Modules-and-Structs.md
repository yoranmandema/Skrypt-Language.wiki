Skrypt implements forms of object oriented programming using modules and structs. Modules can be thought of as 'library' objects that don't have to be instantiated. Structs on the other hand are meant to be instantiated and can be used for when you need multiple instances of a data structure. Both modules and structs can store values, references and functions however, modules can also have nested structs and modules.

# Modules
A basic example of a module is as follows:

```
module SomeModule {
   SomeValue = 1
   
   fn SomeFunction () {
       print(self.SomeValue)
   }

   module SomeNestedModule {
      SomeOtherValue = false
   }

   struct SomeNestedStruct {
      YetAnotherValue = null
   }
}
```

# Structs
A basic example of a struct is as follows:

```
struct SomeStruct {
   SomeValue = 0
   
   fn SomeFunction () {
       print(self.SomeValue)
   }

   fn init (a) {
      self.SomeValue  = a
   }
}
```

Structs can have a special function 'init' which gets called as soon as you construct a new instance of a struct.

# Self
The self keyword is used within functions of modules and structs to allow these functions to manipulate the object they're part of.
