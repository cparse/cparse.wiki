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

### Built-in Function Features

All functions will receive as argument a TokenMap; This TokenMap will contain 