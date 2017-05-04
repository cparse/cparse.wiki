There are two ways to declare new types: Defining a *Primitive Data Type*, which is sightly more efficient, and by defining a *Object Data Type* which is easier to implement.

The engine limits the number of primitive data types to a max of 29.
Furthermore, the engine already contain some Primitive Data Types defined these are:
`STR`, `INT`, `REAL`, `MAP`, `LIST` and a few others that are listed on the `tokType` enumeration defined on [shunting-yard.h](../blob/master/shunting-yard.h).

Implementing a Primitive Data Type is **not** recommended since it requires deep knowledge of the internal mechanics of the calculator.
The sections below will first explain the recommended method of defining new Types as specializations of the type `MAP`, and later it is explained how to create primitive types.

## Creating a Object Data Type

> **Requirements:** To read this section it is recommended to read first the pages: [Defining New Functions]
[functions], [Defining New Operations][operations] and [Creating a Built-in Class][class].

[functions]: ./Defining-New-Functions
[operations]: ./Defining-New-Operations
[class]: ./Creating-a-Built-in-Class

To create a new Object Data Type is like creating a new class as described on [Creating a Built-in Class][class]: It is necessary to first define a TokenMap to represent the class, it should contain:

[class]: Creating-a-Built-in-Class

- A tag attribute to identify the type.
- Any built-in functions that should be available on the type (e.g. `my_type.length()`)

```C++
// The base class for the file objects.
TokenMap BASE_myType;

struct Startup {
  Startup() {
    // Add a tag to identify the type:
    BASE_myType["__type__"] = "my_type";
    
    // Add any functions you believe are necessary, e.g.:
    BASE_myType["sqrt"] = CppFunction(&myType_sqrt, {"power"}, "sqrt");
  }
} Startup;
```

Then it will be needed to define a constructor for the type, e.g. `complex(real_part, complex_part)` could be used as the constructor for a complex numbers type and it could be defined like this:

```C++
packToken default_myType_constructor(TokenMap scope) {
  TokenMap instance = BASE_myType.getChild();

  // Use arguments from `scope` to create new instance of the class:
  instance["real"] = scope["real"];
  instance["complex"] = scope["complex"];

  return instance;
}
```

After that we would need to create operations to interact with this data type. By default the operations `=`, `==` and `!=` will work by default with any new data type, however you might have to redefine operations such as `Complex + Complex`, `Complex - Complex` using the method described in [Defining New Operations][operators], e.g.:

[operators]: ./Defining-New-Operations

```C++
packToken my_complex_sum(const packToken& left, const packToken& right, evaluationData* data) {
  double left_real, left_complex=0;
  double left_real, right_complex=0;

  // Extract the information from both operands:
  if (left->type == MAP) {
    TokenMap mleft = left.asMap();
    // Use `find` to search all the inheritance tree
    // for the type attribute:
    packToken* type = mleft->find("__type__");
    if (type && type->asString() == "my_type") {
      left_real = mleft["real"];
      left_complex = mleft["complex"];
    } else {
      // If one of the maps is not of the expected type reject it:
      throw Operation::Reject();
      // Or if you know there is no more operations possible using a MAP on
      // the left side and the operator "+", you may throw a proper error report:
      throw undefined_operation(data->op, left, right);
    }
  } else if ((left->type & NUM) != 0) {
    left_real = left.asDouble();
  }

  if (right->type == MAP) {
    // ... same as on the previous if ...
  } else if ((right->type & NUM) != 0) {
    right_real = right.asDouble();
  }
  
  // Then create a new "complex" instance:
  TokenMap result = BASE_myType.getChild();
  result["real"] = left_real + right_real;
  result["complex"] = left_complex + right_complex;

  return result;
}
```

Finally, you may register the operations you created on a Startup struct, e.g.:

```C++
struct Startup {
  Startup() {
    // If the plus op precedence was not defined yet:
    OppMap_t& opp = calculator::Default().opPrecedence;
    opp.add("+", 2);

    // Add the operation function to the default opMap:
    opMap_t& opMap = calculator::Default().opMap;
    opMap.add({MAP, "+", NUM}, &my_complex_sum);
    opMap.add({MAP, "+", MAP}, &my_complex_sum);
    opMap.add({NUM, "+", MAP}, &my_complex_sum);
  }
} Startup;
```

Some notes on this implementation: 

1. You should prefer to declare all your operations in the same startup struct, since the order they are defined matters as described on [Operation Matching Loop](https://github.com/cparse/cparse/wiki/Defining-New-Operations#operation-matching-loop) section.

2. Using the `Operator::Reject()` exception is useful but should be avoided. An option to avoid it is to process all your map operations in a single function, e.g.:
  
   ```C++
     opMap.add({MAP, ANY_OP, NUM}, &my_map_operations);
   ```

   Then you could use a `switch (data->op[0]) { ... }` to identify which operator is being used inside the function.