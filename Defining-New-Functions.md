The framework supports a feature to facilitate the declaration of new built-in function. All of the current built-in functions were declared that way, so if you want some examples you can take a look at [functions.cpp][funcs.cpp] file.

[funcs.cpp]: https://github.com/bamos/cpp-expression-parser/blob/master/functions.cpp

### Declaring a new function

To declare a new function you first need a normal C++ function like this one:

```C++
packToken fibonacci(TokenMap scope) {
  int N = scope["N"].asInt();
  if (N == 0) return 0;
  if (N == 1) return 1;
 
  scope["N"] = N-1;
  int result = fibonacci(scope).asInt();
  scope["N"] = N-2;
  return result + fibonacci(scope).asInt();
}
```

Note that the function must return a packToken and receive a TokenMap as argument. The TokenMap will contain all the function arguments, and the TokenMap parent will be the most local scope from where the function is being called.

To make a packToken out from this function use the CppFunction class:

```C++
packToken my_func = CppFunction(&fibonacci, {"N"});
```

You may optionally add a name to it:

```C++
packToken my_func = CppFunction(&fibonacci, {"N"}, "fibonacci");
std::cout << my_func << std::endl; // [Function: fibonacci]
```

Last but not least, insert it wherever you want, for instance the default global scope:

```C++
struct MyStartupClass {
  MyStartupClass() {
    // This constructor will be executed once before main()
    TokenMap& global = TokenMap::default_global();
    global["fibonacci"] = CppFunction(&fibonacci, {"N"});
  }
// Make sure to write an instance name here:
} MyStartupInstance;
```

### Built-in Functions Features

All built-in functions will receive a TokenMap as argument, in which all the actual values they will use will be stored as key-valued items. There are a total of 4 types of key-valued arguments a function will receive:

1. One item for each required argument.

   If the user does not provide one of the required arguments it's respective value will be set to None.

2. One key-valued item will always be named "this".
   This item will represent the TokenMap where the function called is stored in. If the function is not stored in
   a TokenMap, it will point the the most local scope.

3. One key-valued item will always be named "args", this argument will contain
   any extra positional arguments passed to the function. For example if the fibonacci function above, was called like this:
  
   ```C++
   calculator::calculate("fibonacci(10, 1, 2, 3)");
   ```
   
   The "args" argument would contain the TokenList: `[1, 2, 3]`
   
   This feature is useful when declaring functions that accept multiple arguments, like a `print()` or `sum()` function.
   
4. One key-valued item will always be named "kwargs", short for key-word arguments. This special feature is optional,
   and can be removed from your programming language if you don't want it, but it works like Python key-word arguments.
   The special operator used to generate key-word arguments is the `:`, so if one could call the fibonacci function
   like this:

   ```C++
   calculator::calculate("fibonacci('N':10, 'a':1, 'b':2, 'c':3)");
   ```

   This would result in a kwargs containing the TokenMap: `{ "a": 1, "b": 2, "c": 3 }`.
   Note that if the key of the argument is one of the required arguments (e.g. 'N') it won't appear on kwargs,
   but instead as the value of the respective argument. So the call above would return the same as `fibonacci(10)`.