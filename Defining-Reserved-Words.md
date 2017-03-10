The framework supports a feature to allow an user to describe a custom parser to be used to parse reserved words. This is very useful, you can use it to define constant values like: True, False, Null etc. Or you can use them for more complex concepts, for example:

```C++
calculator::calculate("my_instance = new my_class(arg1, arg2);");
```

The new operator has a special meaning and will parse the rest of the expression with different rules. For instance my_class is not a function so if the normal rules were to be applied it would throw an exception stating that the call operator `()` is undefined for the operands my_class and (arg1, arg2).

So although this is an advanced feature it is quite useful, and is not too hard to use.

### Declaring a new Reserved Word

To declare a new reserved word you must declare a custom parser as a function like this:

```C++
// expr starts right after the key-word, so if you print expr,
// you'll see the part of the expression that was not parsed yet.
void TrueParser(const char* expr, const char** rest, rpnBuilder* data) {
  data->handle_token(trueToken->clone());
}
```

After that you just need to add it to the reserved words map:

```C++
struct Startup {
  Startup() {
    parserMap_t& parser = calculator::Default().parserMap;
    parser.add("True", &TrueParser);
  }
} Startup;
```

### Declaring a new Reserved Character

A reserved character is almost the same thing as a reserved word and it is declared in much the same way, e.g.:

```C++
struct Startup {
  Startup() {
    parserMap_t& parser = calculator::Default().parserMap;
    // Reserved word:
    parser.add("//", &SlashCommentParser);
    // Reserved character:
    parser.add('/', &RegExpParser);
  }
} Startup;
```

It is useful when you want a character to have a meaning regardless of the character that follows it, e.g. the `=` character on the expression:

```C++
v =-1
```

Should be interpreted just like:

```C++
v = -1
```

This would not be possible if `=` was a reserved word, since the interpreter would read both characters `=-` as a single operator.
 
### A More Advanced Example

> TODO: This section must be reviewed and the example tested

In the case of the `new` reserved word it is a little more complicated.

We actually need to parse some code. On the code below for example we
implement the `new` operator as an alias to the built-in `new()` function.

Please note that this code was not tested, and it skips some error checking
that would be nice to have in a real world example:

```C++
// Note: This code has not been tested yet
// Lets for example replace the call to new for a call to the function new:
void NewParser(const char* expr, const char** rest, rpnBuilder* data) {
  // Parse the class name:
  packToken Class = calculator(expr, data->scope, "(", &expr);
  // Skip the '(':
  ++expr;

  // Parse the arguments:
  TokenList args = calculator::calculate(expr, data->scope, ")", &expr).asList(); 
  // Skip the ')':
  ++expr;

  // Add the Class as first argument:
  args.list().push_front(Class);
  
  // Execute the `new` function:
  Function* new_func = TokenMap::default_global()["new"].asFunc();
  packToken result = Function::call(scope, new_func, &args, scope);
  
  // Set the rest pointer to where we stopped parsing:
  *rest = expr;
  
  // Return a clone of result, (the clone is of the TokenBase* type)
  data->handle_token(result->clone());
}
```