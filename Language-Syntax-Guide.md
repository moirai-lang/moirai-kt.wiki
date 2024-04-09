The Moirai Programming Language has a syntax that is inspired by Kotlin and Scala. Many language constructs are prefixed with a keyword to aid the parser in determining what follows. The key distinguishing feature of Moirai is the Fin type parameter, which allows the Halting Problem to be solved for all programs written in Moirai. While many other languages feature while loops and recursion, Moirai does _not_ support these features.

# Script Types

In Moirai, there are three distinct types of files. The intent of this design choice is to acknowledge that caching of semantic artifacts (types/symbols) is required for performance reasons in a serverless application.

## Pure Transient
Files sent over a network which do not import anything at all, using only base language features (In the serverless cloud function analogy, this type of script replaces JSON. Note: No JSON is ever sent over the network).

The syntax is very simple, just make a file and _omit_ the transient script statement, _omit_ the script keyword, and have exactly _zero_ import statements. The script should bypass the file header part of the grammar and start writing definitions or expressions directly.

## Transient Script
Files sent over a network which have **exactly one import**, and they use the API available in that single import in addition to base language features (In the serverless cloud function analogy, this type of script replaces JSON. Note: No JSON is ever sent over the network).

To create such a file, add the following to the top of the file: `transient script my.network.api` where my.network.api is the name of the single file being imported.

## Library Scripts
Files that can _never_ be sent over the network, which can contain an arbitrary number of imports, which can freely use the API available in all imports, and which can use base language features (In the serverless cloud function analogy, this type of script replaces the cloud function code itself).

The syntax to create such a file is to use the **script** keyword and give the script a name, then add zero or more imports:

```
script my.network.api
import my.first.import
import my.second.import
```

Once this script has been compiled and stored in a cache, it can then be imported in a transient script using the `transient script my.network.api` syntax.

# Data Types
Moirai features the following basic types:

* Unit: Similar to the void keyword in many languages, functions can return Unit if the return value is unimportant.
* Boolean: true or false
* Int: A numeric type that represents the platform array index type. On many platforms, this type represents a 32-bit signed integer.
* Char: A Unicode character.
* None: An object that is part of the Option sum type. Note that Moirai does _not_ have the native concept of null.

Unlike many languages, the following types in Moirai are parameterized with a Fin type parameter.

* String: The native string type is parameterized with a Fin parameter because users can invoke the toCharArray member function and then iterate through the resulting List in a loop.
* Decimal: The infinite-precision decimal type is parameterized with a Fin parameter because users can invoke the toString member function, and then invoke the toCharArray member function on that string, and finally iterate through the resulting List in a loop.

Moirai provides the following collection types:

* List
* MutableList
* Dictionary
* MutableDictionary
* Set
* MutableSet

These collection types are all parameterized with a Fin type parameter to prevent them from growing too large. In cases where loops can be used over a collection, the Fin type parameter also allows the compiler to determine the cost to execute a loop.

Two sum types are provided by Moirai:

* Option
* Either

Finally, the following record types are provided:

* Pair: Used to initialize Dictionary values.
* Some: Part of the Option sum type.
* Left: Part of the Either sum type.
* Right: Part of the Either sum type.

# Variables
Local variables can be defined using the **mutable** and **val** keywords. If the **val** keyword is used, then the variable can never be modified.
```
mutable x = 0
val y = 0
```

An optional type qualifier can be provided. If the type qualifier is missing, the type checker will perform a basic bottom-up type inference from the result of the expression on the right.
```
val x: Int = 0
val y = 0
```

# Functions
A basic function can be defined as follows:
```
def f(x: Int, y: Int): Int {
   x + y
}
```

This function can then be invoked with the following code:
`f(5, 6)`

You can add a type parameter to functions as well:
```
def f<T>(x: T, y: T): T {
   x
}
```

You can also add Fin type parameters:
```
def size<E, O: Fin>(x: List<E, O>): Int {
   mutable res = 0
   for(e in x) {
      res = res + 1
   }
   res
}
```

This function can be invoked as follows:
```
val x = List(1, 2, 3)
size(x)
```

Note that explicit type parameters are _not_ required when invoking a function. Moirai uses limited constraint-based type inference to determine what types to use in the instantiation given the formal arguments to the function.

Higher-order functions can also be defined:
```
def f(g: (Int, Int) -> Int, x: Int, y: Int): Int {
   g(x + y, x - y)
}
```

In order to invoke higher-order functions, a lambda is required:
`f(lambda (x: Int, y: Int) -> x * y, 4, 3)`

Note that the name of an existing function cannot be passed into higher-order functions directly. Lambda expressions are required to invoke higher-order functions! This restriction aids in the topological sort phase of semantic analysis. Specifically, it helps prevent recursion.

# Cost Expressions
Under the hood, the language features primitives for calculating the Worst Case Execution Time (WCET). These primitives are called Cost Expressions. There are five Cost Expression types:

1. Number literals
1. The name of a Fin type parameter
1. The Max operator, used by **if** and **match**
1. The Mul operator, used by **for**
1. The Sum operator, which can be used when appending collections

These Cost Expressions can be used in type literals. For example:

```
List<T, Max(M, N)>
```

The order of the arguments usually does not matter. The type checker will rewrite the Cost Expression into a canonical form. This is possible because mathematically speaking, Max, Mul, and Sum operators are all commutative.

# Expressions (In Order of Precedence, High to Low)
Any expression can be wrapped in parenthesis:
`(expr)`

Lines can also be composed into block expressions. The final expression in a block will be the return value of that block.
```
{
   val x = expr
   val y = expr
   expr
}
```

The dot operator can be used to invoke member functions:
```
ident<param>.method(formal, formal)
ident.method(formal, formal)
```

Ground functions can be invoked as an expression:
```
ident<param>(formal, formal)
ident(formal, formal)
```

Square brackets can be used to index into lists and dictionaries:
`list[index]`

The match expression is used to unpack sum types. Within the case block, an implicit variable named **it** will be provided, with the correct type. The total cost of the match expression uses the Max operator on the Fin cost expressions of each branch.
```
match (s) {
   case Left { it.value * 2 }
   case Right { it.value * 3 }
}
```

The match expression also supports custom variable names. The syntax is very similar to the for loop.
```
match (x in s) {
   case Left { x.value * 2 }
   case Right { x.value * 3 }
}
```

If-else expressions come in three flavors. In the most basic flavor, the return type of the if expression is inferred from the two branches. The total cost of the if expression uses the Max operator on the Fin cost expressions or each branch.
```
if(b) {
   expr
} else {
   expr
}
```

The else block is optional, in which case the return type of the expression is Unit. As with most languages, if expressions can be chained together into long if-else chains.

Lambda expressions can be used to invoke higher-order functions:
```
lambda (p1: Int, p2: Int) -> {
   val x = expr
   val y = expr
   expr
}
```

Note the type annotations on the lambda arguments are _not_ optional.

The following unary operators are provided by Moirai:
* Unary Not `-`
* Unary Negate `!`

The following binary operators are provided:
* Mul `*`, Div `/`, Mod `%`
* Add `+`, Sub `-`
* Order `> < >= <=`
* Equality `== !=`
* And `&&`
* Or `||`

The following literals count as expressions:
* Decimal `1.1`
* Int `1`
* Boolean `true false`
* Char `'a'`
* String `"Hello world!"`

The **to** operator can be used to quickly make instances of the Pair data type:
`1 to 2`

Finally, a simple identifier is a valid expression with the lowest precedence:
`ident`

# Loops
The Moirai language only provides a single loop statement. Unlike most languages, while and do-while loops are not allowed, and index-based for loops are also not allowed. In order to loop, a collection is required. This is often called foreach in other languages, and it is the only loop in Moirai.
```
mutable max = 0
for(item in list) {
   if(item > max) {
      max = item
   }
}
```

If no variable name is provided, an implicit variable named **it** will be generated by the compiler.
```
mutable max = 0
for(list) {
   if(it > max) {
      max = it
   }
}
```

# User-Defined Types
Users can define their own record types using the record keyword:
```
record A(val x: Int, val y: Int)
```

Records can be constructed by calling the constructor:
```
val a = A(5, 6)
```

And fields can be accessed using the dot operator:
`a.x`

Parameterized records can also be defined:
```
record A<T>(val x: T, val y: T)
```

Trivial objects can also be defined:
```
object MyObject
```

Objects are singletons. Records and objects _cannot_ have member functions.