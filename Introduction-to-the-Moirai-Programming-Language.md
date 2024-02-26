To understand Moirai, ask the following questions first:

* Why can't I send raw JavaScript code over the network and have the server execute it and return a response?
* Why are serverless/cloud function technologies based on timeouts, why are they always single-tenant, why are they so expensive, and why do they have long cold-start times?

The answer to these questions both involve security:

* Users would be able to send while(true) scripts over the network and eat up all the threads, taking down the service.
* Users might somehow jailbreak the execution of their script and gain access to customer data for other tenants.

In Moirai, the Worst-Case Execution Time (WCET) for every script is known at compile time, before execution even starts. This is accomplished by making all collections dependently-typed on a pessimistic upper-bound. This unique property of the Moirai programming language makes it safe for multi-tenant cloud function/serverless technologies. Moirai is even safe enough to support arbitrary cross-machine code injections, even from untrusted machines.

# Language Use Cases

* Multi-tenant serverless/cloud compute services with no cold start time.
* Replace JSON requests when invoking web APIs.
* To very quickly update scripts in a live service without needing a full deployment.
* As a workflow language.
* As a config language.
* As a build tool language.

# Method for Calculating Worst-Case Execution Time
Every collection is dependently-typed on a pessimistic upper bound (called Fin). You can only loop if you have a collection. Moirai does not support the **while**, **do while**, or **for** loops. Recursion is impossible because all function invocations are topologically sorted.

Every node in the AST generates a **cost expression**, which is a deeply-nested operator tree, which applies the Max, Mul, and Sum operators to Fin type parameters. The cost expression is itself a type of AST, with its own interpreter. The cost expression for the entire program is executed and if the resulting value is too high, the program is rejected by the server before execution begins.

# Worst-Case Execution Time Examples
The following code can be sent over a network in a POST request to be executed by a server:
```
def maxOf<O: Fin>(list: List<Int, O>): Int {
     mutable max = 0
     for(item in list) {
         if(item > max) {
             max = item
         }
     }
     max
 }
 
 val list = List(4, 7, 2, 1, 9, 8)
 maxOf(list)
```
This code defines a function called maxOf, which accepts a list of unknown size. This function is then called. The server is able to run this code safely because it can infer that the type parameter named O needs to be substituted with the integer constant 6. This means that the list will only ever have 6 elements, allowing the for loop to iterate only 6 times. The compiler will be OK with this computation, and return a result to the sender.

By contrast, the compiler will reject the following computation:
```
def f(g: (Int, Int) -> Int): Int {
    val x = List(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
    for(c in x) {
        for(d in x) {
            g(c, d)
        }
    }
    x[0]
}

f(lambda (c: Int, d: Int) -> {
    val x = List(0, 1, 2, 3, 4, 5, 6, 7, 8, 9)
    for(a in x) {
        for(b in x) {
            a + b + c + d
        }
    }
    x[0]
})
```
This code attempts to sneak past the total cost calculator by using higher-order functions. However, the compiler is smart enough to detect that this code will iterate 10,000 times, which is unacceptable. The computation is rejected and the server returns an error.

# As a Replacement for Data Transfer Formats (JSON/XML)
Arbitrary code sent over a network is also safe to execute. For this purpose, most existing products start with JSON and add Lisp-like features or embedded Abstract Syntax Trees.

```
// Trivial solution, JSON with an embedded Abstract Syntax Tree.

{ "op": "plus", "args": [ { "arg0": 5 }, { "arg1": 6 } ] }

// Slightly better solution, but strings need to be escaped. Nested code becomes unreadable.

{ "script": "(+ 5 6)" }

// Moirai code, sent over a network and directly executed by the server.

5 + 6
```

The absolute upper limit to the execution cost of Moirai code is determinable at compile-time. The Halting Problem is solved per-request. To accomplish this, all collections are dependently-typed on a pessimistic upper bound, called Fin. Because Moirai cannot access the file system of the host machine, and because the cost-to-execute is known at compile time, arbitrary cross-network code injections are generally safe.

Moirai is _not_ a JSON generator. Moirai replaces JSON completely. At no point is JSON sent over the network, and at no point does the destination server deserialize Moirai into another language. The request sent over the network and the cloud function code are both written in Moirai.

# Etymology
Moirai is a term from ancient Greek mythology. It refers the three sisters who personify destiny.