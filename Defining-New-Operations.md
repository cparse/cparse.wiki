Declaring new operations is much like declaring new functions. The only difference is that to add a new operation to the `default operations map` you must specify which operands and operator it will accept (e.g. `{NUM, "*", NUM}`).

Since all builtin operations (except the assignment "=" and the call "()" operations) are defined using this method, you can take a look on how it is done on the [builtin-operations.cpp file][builtin].

[builtin]: ../blob/master/builtin-operations.cpp

To understand which built-in types of tokens exist read the [Basic Token Types page][types], this will be useful when declaring new operations.

[types]: ./Basic-Token-Types

### Declaring New Operations

The first thing to do is to declare a function describing how the operation should behave:
```C++
packToken my_sum(const packToken& left, const std::string& op, const packToken& right) {
  return left.asDouble() + right.asDouble();
}
```

Note that since the return type is a packToken you can use its constructors, meaning you can return, integers, doubles, TokenMaps, TokenLists, etc and they will be converted automatically to packTokens.

The second step is to add it to the `default operation map` so it can be accessed by the calculator class.

This step is a little more complicated than it was when adding a new function for 2 reasons:

1. You must declare all operators precedence before declaring the operations.
2. The order you add the operations to the `default operations map` is important, since the operations added earlier will be evaluated earlier, and if they execute all remaining operations will be ignored.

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
### Operator's Precedence

About operators precedence: it is a relative value that describes which operator should be evaluated first. For example the operator "*" should have a greater precedence (smaller number) than the operator ("+"), since in conventional math we expected the expression `2 + 2 * 2` to result in 6 instead of 8.

Note that the smaller the number represents greater precedence. So if you wanted to define the operator "*" to have more precedence than "+" you should set it to 0 or 1, that are valid values and are smaller than the precedence of "+" which was set to 2.

To have a better idea of how this is done, you should check the Startup class of [builtin-operations.cpp file][builtin] under the namespace `builtin_operations`. This class has all the built-in operations declared in a sane order and with sane precedences.

### Operation Matching Loop

> Under costruction