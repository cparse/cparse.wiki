Declaring new operations is much like declaring new functions. The only difference is that to add a new operation to the `default operations map` you must specify which operands and operator it will accept (e.g. `{NUM, "*", NUM}`).

To understand which built-in types of tokens exist read the [Basic Token Types page][types], this will be useful when declaring new operations.

[types]: ./Basic-Token-Types

### Declaring New Operations

The first thing to do is to declare a function describing how the operation should behave:
```C++
packToken my_sum(const packToken& left, const std::string& op, const packToken& right) {
  return left.asDouble() + right.asDouble();
}
```

Note that since the return type is a packToken you can use its constructors, meaning you can return, integers, doubles, TokenMaps, TokenLists, etc.

The second step is to add it to the `default operation map` so it can be accessed by the calculator class.

This step is a little more complicated than it was when adding a new function for 2 reasons:

1. You must declare all operators precedence before declaring the operations.
2. The order you add the operations to the `default operations map` is important, since the operations added earlier will be evaluated earlier, and if they return all remaining operations will be checked.

```C++
struct Startup {
  Startup() {
    OppMap_t& opp = calculator::default_opPrecedence();

    // Define its precedence relative to other operations
    // any number between 0 and 0x7FFFFFF is a valid precedence.
    // The smaller the number the greater is its precedence.
    opp["+"] = 2;

    // Add it to the default opMap:
    opMap_t& opMap = calculator::default_opMap();
    opMap.add({NUM, "+", NUM}, &my_sum);
  }
} Startup;
```

About operators precedence: it is a relative value that describes which operator should be evaluated first. For example the operator "*" should have a greater precedence (smaller number) than the operator ("+"), since in conventional math we expected the expression `2 + 2 * 2` to result in 6 instead of 8.

Note that the smaller the number represents greater precedence. So if you wanted to define the operator "*" to have more precedence than "+" you should set it to 0 or 1, that are valid values and are smaller than the precedence of "+" which was set to 2.

To have a better idea of how this is done, you should check the Startup class of [builtin-operations.cpp file][builtin] under the namespace `builtin_operations`. This class has all the built-in operations declared in a sane order and with sane precedences.

[builtin]: ../blob/master/builtin-operations.cpp

### Understanding the build_mask() function

The build_mask() arguments must be one of the existing types. You can see all of them on the code snippet below:

```C++
enum tokType {
  // Base types:
  // Note: The mask system accepts at most 29 (32-3) different base types.
  NONE, OP, VAR, STR, FUNC,

  // Numerals:
  NUM = 0x20,   // Everything with the bit 0x20 set is a number.
  REAL = 0x21,  // == 0x20 => Real numbers.
  INT = 0x22,   // == 0x20 + 0x1 => Integers are numbers.

  // Complex types:
  IT = 0x40,      // Everything with the bit 0x20 set is an iterator.
  LIST = 0x41,    // == 0x20 + 0x01 => Lists are iterators.
  TUPLE = 0x42,   // == 0x20 + 0x02 => Tuples are iterators.
  STUPLE = 0x43,  // == 0x20 + 0x03 => ArgTuples are iterators.
  MAP = 0x44,     // == 0x20 + 0x04 => Maps are Iterators

  REF = 0x80,

  ANY_TYPE = 0xFF
};
```

Most of them are explained on the [Basic Token Types][types] page. For the others:

1. NUM = 0x20
2. IT = 0x40
3. ANY_TYPE = 0xFF

These 3 values, are used when you want the left or the right token to be any of a set of tokens. For example, on the operation describe above where 2 real numbers are add, we could change the required types to:

```C++
const opID_t getMask() { return Operation::build_mask(NUM, NUM); }
```

If we did it the operation would accept integers or real operands.

The types IT refer to Iterable types, these are: `LIST`, `TUPLE` and `MAP`. If you want to define an operation that will rely on the fact that these 3 extend the Iterable interface, you could set its mask for `IT`.

Last, but not least, sometimes you want your operation to work with any operand on the left and/or the right side. To do that use the special meaning type: `ANY_TYPE`. It is useful for example for the operator `==` and `!=`. Since they work for every type anyway.

### Using the BaseOperation super class

When using the BaseOperation super class the only change is that the virtual exec() function you must overwrite works with a type that is normally hidden inside the library, the `TokenBase*` type. There are 2 advantages on doing it:

1. This is the native format the calculator uses within itself. So when you use the Operation class's exec() function you have the overhead of creating 2 temporary packTokens and destroying them right after the function returns.

2. The packToken protects you from managing memory for the `TokenBase*`. So when using the Operation super class if you would like to return the right or left Token as result of the operation, you won't be able to do that; What actually happens is that the original token is copied into the result one, and the original (left or right token) are deleted.

So to make your calculator as fast as possible you should use the BaseOperation super class as base for most of your operations.

To do it, there is just one extra rule: Delete the left and right tokens if and only if you are returning a valid result, i.e. if you will throw or return a NULL pointer don't delete these tokens yourself:

```C++
struct myOperation : public BaseOperation {
  const opID_t getMask() { return Operation::build_mask(REAL, REAL); }
  TokenBase* exec(TokenBase* left, const std::string& op, TokenBase* right) {

    if (left->type == REAL && right->type == REAL) {
      // The Token<double> type inherits from TokenBase and is the
      // default type used for REAL tokens:
      double dleft = static_cast<Token<double>*>(left)->val;
      double dright = static_cast<Token<double>*>(right)->val;
      delete left;
      delete right;
      return dleft + dright;
    } else {
      return 0;
    }
  }
// Make sure to declare a static instance of this class:
} myOperation;
```