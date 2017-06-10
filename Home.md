![](https://github.com/hurlybird/Duck/blob/development/DuckLogo.png)

# Quick Start

[[Building the library]]  
[[Initializing the Runtime]]  
[[Reference Counting]]

# Runtime

[[Classes & Objects]]  
[[Interfaces]]  
[[Message Handlers]] 
[[Properties]]  
[[Reflection]]

# Libary

### Data Types

[DKData](https://github.com/hurlybird/Duck/blob/development/Source/DKData.h) |
[DKString](https://github.com/hurlybird/Duck/blob/development/Source/DKString.h)

[DKBoolean](https://github.com/hurlybird/Duck/blob/development/Source/DKBoolean.h) |
[DKNumber](https://github.com/hurlybird/Duck/blob/development/Source/DKNumber.h) |
[DKPair](https://github.com/hurlybird/Duck/blob/development/Source/DKPair.h) |
[DKStruct](https://github.com/hurlybird/Duck/blob/development/Source/DKStruct.h)

### Containers

*Interfaces*  
[DKCollection](https://github.com/hurlybird/Duck/blob/development/Source/DKCollection.h) |
[DKList](https://github.com/hurlybird/Duck/blob/development/Source/DKList.h) |
[DKDictionary](https://github.com/hurlybird/Duck/blob/development/Source/DKDictionary.h) |
[DKSet](https://github.com/hurlybird/Duck/blob/development/Source/DKSet.h)

*Types*  
[DKArray](https://github.com/hurlybird/Duck/blob/development/Source/DKArray.h) |
[DKLinkedList](https://github.com/hurlybird/Duck/blob/development/Source/DKLinkedList.h) |
[DKHashTable](https://github.com/hurlybird/Duck/blob/development/Source/DKHashTable.h) |
[DKBinaryTree](https://github.com/hurlybird/Duck/blob/development/Source/DKBinaryTree.h) |
[DKGraph](https://github.com/hurlybird/Duck/blob/development/Source/DKGraph.h)

### Common Interfaces

[DKAllocation](https://github.com/hurlybird/Duck/blob/development/Source/DKAlloction.h) |
[DKCopying](https://github.com/hurlybird/Duck/blob/development/Source/DKCopying.h)

[DKComparison](https://github.com/hurlybird/Duck/blob/development/Source/DKComparison.h) |
[DKConversion](https://github.com/hurlybird/Duck/blob/development/Source/DKConversion.h) |
[DKDescription](https://github.com/hurlybird/Duck/blob/development/Source/DKDescription.h) |
[DKLocking](https://github.com/hurlybird/Duck/blob/development/Source/DKLocking.h)

[DKBuffer](https://github.com/hurlybird/Duck/blob/development/Source/DKBuffer.h) |
[DKStream](https://github.com/hurlybird/Duck/blob/development/Source/DKStream.h)

### Thread Synchronization

[DKThread](https://github.com/hurlybird/Duck/blob/development/Source/DKThread.h) |
[DKThreadPool](https://github.com/hurlybird/Duck/blob/development/Source/DKThreadPool.h)

[DKMutex](https://github.com/hurlybird/Duck/blob/development/Source/DKMutex.h) |
[DKCondition](https://github.com/hurlybird/Duck/blob/development/Source/DKCondition.h) |
[DKReadWriteLock](https://github.com/hurlybird/Duck/blob/development/Source/DKReadWriteLock.h)

### File I/O

[DKFile](https://github.com/hurlybird/Duck/blob/development/Source/DKFile.h) - File Streams  
[DKEgg](https://github.com/hurlybird/Duck/blob/development/Source/DKEgg.h) - Binary Serialization  
[DKJSON](https://github.com/hurlybird/Duck/blob/development/Source/DKJSON.h) - JSON Serialization  
[DKShell](https://github.com/hurlybird/Duck/blob/development/Source/DKShell.h) - Multipart data  
[DKXML](https://github.com/hurlybird/Duck/blob/development/Source/DKXML.h) - XML Parsing

### Everything Else

[DKEnum](https://github.com/hurlybird/Duck/blob/development/Source/DKEnum.h) - Mapping Strings to Integars  
[DKPredicate](https://github.com/hurlybird/Duck/blob/development/Source/DKPredicate.h) - Logical Predicates

[DKPlatform](https://github.com/hurlybird/Duck/blob/development/Source/DKPlatform.h) - System Utilities  
[DKConfig](https://github.com/hurlybird/Duck/blob/development/Source/DKConfig.h) - Build Configuration  
[DKEncoding](https://github.com/hurlybird/Duck/blob/development/Source/DKEncoding.h) - Binary Type Info  
[DKUnicode](https://github.com/hurlybird/Duck/blob/development/Source/DKUnicode.h) - Unicode Support Functions

*Low-Level Storage Types*  
[DKByteArray](https://github.com/hurlybird/Duck/blob/development/Source/DKByteArray.h) |
[DKGenericArray](https://github.com/hurlybird/Duck/blob/development/Source/DKGenericArray.h) |
[DKGenericHashTable](https://github.com/hurlybird/Duck/blob/development/Source/DKGenericHashTable.h) |
[DKNodePool](https://github.com/hurlybird/Duck/blob/development/Source/DKNodePool.h)

# Project Goals & Road Map

1. Additions to the library should keep the core library size in mind. The idea is something like *libc*, not *Boost*.
2. Modifications to the library should consider not breaking compatibility, yet prefer fixing inconsistent and unintuitive patterns and always remove anything that is patently unsafe.
3. Performance is important--up to a point. Readability and portability take precedence.

**Some possible areas for future development:**

Networking and HTTP utilities would be nice, but an argument could be made that you
should really use system provided ones for security. Something like NSURL would be a
good first step.

A proper time/date class, or formatting functions that work with DKNumber. Heck,
improved (or any) locale support would be good.

A string syntax for predicates similar to NSPredicate. The main question is whether
to use a prefix notation (easy implementation) or infix notation (more readable).

Improved hash table performance. The current implementation uses quadratic hashing,
which is reasonably fast, but wastes memory (load must be < 0.5), and is only about
half the speed of NSDictionary.

More unicode support. DKString currently supports enough UTF-8 for basic string
functions, but more powerful string comparison and locale support would be nice.
The main question is how much of the ICU package to include before it makes
sense to just link against the whole library.

Regular expression support is certainly a nice-to-have. It'd likely be implemented
as DKString wrappers around the ICU regex library.