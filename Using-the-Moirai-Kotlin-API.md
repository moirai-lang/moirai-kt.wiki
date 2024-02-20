# The Public API

In the Kotlin programming language, the **internal** keyword is used to prevent external libraries from accessing symbols (technically in Java Bytecode it is still possible to see and invoke the missing symbols). The internal keyword is used extensively throughout the Moirai code base to prevent mutable or confusing data structures from being exposed to end users.

Moirai exposes the following public API in the Kotlin library, when imported:

* ScriptType.kt
* ExecutionCache.kt
* SourceStore.kt
* Errors.kt
* CompilerFrontend.kt
* Value.kt
* Eval.kt

# Script Types

In Moirai, there are three distinct types of files:

1. **Pure Transient**: files sent over a network which do not import anything at all, using only base language features (In the serverless cloud function analogy, this type of script replaces JSON. Note: No JSON is ever sent over the network).
1. **Transient Script**: files sent over a network which have **exactly one import**, and they use the API available in that single import in addition to base language features (In the serverless cloud function analogy, this type of script replaces JSON. Note: No JSON is ever sent over the network).
1. **Library Scripts**: files that can _never_ be sent over the network, which can contain an arbitrary number of imports, which can freely use the API available in all imports, and which can use base language features (In the serverless cloud function analogy, this type of script replaces the cloud function code itself).

# Execution Strategies

There are two general strategies for executing scripts.

1. The first strategy is the clean, full topological sort strategy. It is very expensive and is unsuited for production environments.
1. The second strategy is to store **Library** scripts in a cache, and then only ever execute **Transient** and **Pure Transient** scripts using the **eval** method.

## Examples
The best place to find examples is TestUtils.kt which contains the following methods:

1. **testEval**: This demonstrates the first (slower) execution strategy.
1. **testGradual**: This demonstrates the second (cache aware) execution strategy.

# Requirements to Execute a Script

Users who are new to the Moirai Programming Language may be surprised to find out that the **eval** method in Eval.kt requires certain interfaces to be implemented by the user. _No useful default implementations are provided._

## ExecutionCache
This interface abstracts the concept of **in-memory** caching of semantic artifacts. Note that semantic artifact formats are defined using the **internal** keyword in Kotlin and are therefore unable to be serialized by end users for the purpose of storing them out-of-memory. With this cache in place, Transient Scripts are able to be executed very quickly by importing the pre-compiled symbols (for the single **import**) from the cache. The exact strategy is left up to the implementer, for example Least Recently Used (LRU) might produce good performance for most users.

## SourceStore
This interface abstracts the concept of storing source code out-of-memory, for example on the hard disk, in a database, or to be furnished by an external web service.