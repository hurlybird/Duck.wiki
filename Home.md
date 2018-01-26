![](https://github.com/hurlybird/Duck/blob/development/DuckLogo.png)

The Duck Object Library is an object system and library for "duck-typed" programming in C. It takes many cues from Objective-C, CoreFoundation and COM, yet is small and readable enough to be easily ported to platforms where using
those is inconvenient.

The Duck source is free software distributed under the [MIT License](https://github.com/hurlybird/Duck/blob/development/LICENSE). The packages
in the 'ThirdParty' directory are distributed according to their respective
licenses, but are similarly unrestrictive.

[[Project Goals and Roadmap]]

# Quick Start

[[Building the library]]  
[[Initializing the Runtime]]  
[[Object Life Cycle]]

# Runtime

[[Classes and Objects]]  
[[Interfaces and Message Handlers]]  
[[Properties]]  
[[Reflection]]

# Libary

These pages are links to the library headers, of which some are better documented than others. Eventually the headers may be supplemented by external documentation, but for now it's just a good place to get a grasp on where things are.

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

# Third Party

* [ICU4C](http://site.icu-project.org) - Unicode support ([License](https://github.com/hurlybird/Duck/blob/development/ThirdParty/icu/LICENSE))  
* [yxml](https://dev.yorhel.nl/yxml) - XML Parsing ([License](https://github.com/hurlybird/Duck/blob/development/ThirdParty/yxml/COPYING))