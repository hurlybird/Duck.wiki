![](https://github.com/hurlybird/Duck/blob/development/Duck.png)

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

[DKBoolean](https://github.com/hurlybird/Duck/blob/development/Source/DKBoolean.h) |
[DKData](https://github.com/hurlybird/Duck/blob/development/Source/DKData.h) |
[DKNumber](https://github.com/hurlybird/Duck/blob/development/Source/DKNumber.h) |
[DKPair](https://github.com/hurlybird/Duck/blob/development/Source/DKPair.h) |
[DKString](https://github.com/hurlybird/Duck/blob/development/Source/DKString.h) |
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

*Low-Level Utilities*  
[DKByteArray](https://github.com/hurlybird/Duck/blob/development/Source/DKByteArray.h) |
[DKGenericArray](https://github.com/hurlybird/Duck/blob/development/Source/DKGenericArray.h) |
[DKGenericHashTable](https://github.com/hurlybird/Duck/blob/development/Source/DKGenericHashTable.h) |
[DKNodePool](https://github.com/hurlybird/Duck/blob/development/Source/DKNodePool.h)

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

[DKEncoding](https://github.com/hurlybird/Duck/blob/development/Source/DKEncoding.h) - Binary Type Info  
[DKEnum](https://github.com/hurlybird/Duck/blob/development/Source/DKEnum.h) - Mapping Strings to Integars  
[DKPredicate](https://github.com/hurlybird/Duck/blob/development/Source/DKPredicate.h) - Logical Predicates  
[DKUnicode](https://github.com/hurlybird/Duck/blob/development/Source/DKUnicode.h) - Unicode Support Functions

# Project Goals & Road Map

* Better (any?) documentation
* Improved test cases.
* Modifications to the library should consider not breaking compatibility, yet prefer fixing inconsistent and unintuitive patterns and always remove anything that is patently unsafe.
* Additions to the library should keep the core library size in mind. The idea is something like *libc*, not *Boost*.