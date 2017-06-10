Objects in Duck are allocated and initialized just like they are in Objective-C, but since the C syntax is clunkier, Duck code typically uses macros to make things easier to read.

```C
    // The DKNew() macro allocates and initializes an object...
    DKObjectRef object1 = DKNew( SomeClass() );

    // ...which is really just another way of writing
    DKObjectRef object2 = DKInit( DKAlloc( SomeClass() ) );

    // Many objects provide initializers beyond DKInit()...
    DKStringRef string1 = DKStringInitWithCString( DKAlloc( DKStringClass() ), "Look, Jane. See Spot." );

    // ...and its customary to provide macros to make these prettier
    DKStringRef string2 = DKNewStringWithCString( "Look Jane. See Spot." );
```

Reference counting works almost exactly like pre-ARC reference counting in Objective-C. You retain objects with `DKRetain`, release them with `DKRelease` and add them to the current autorelease pool with `DKAutorelease`.

```C
    // Allocate and intialize a new string -- the reference count starts at 1
    DKStringRef myString = DKNewStringWithCString( "See Spot run." );

    // Retain the string -- the reference count is now 2
    DKRetain( myString );

    // Release the string -- the reference count is again 1
    DKRelease( myString );

    // Add the string to the autorelease pool -- the reference count remains 1
    // until the autorelease pool is drained
    DKAutorelease( myString );
```

Similar to Apple's Objective-C conventions, functions/macros that begin with `DKAlloc`, `DKNew` or `DKCopy` return an object that must be released by the caller. All other functions return objects that, unless retained by the caller, are valid only until the current autorelease pool is drained.

```C
    // string1 has a reference count of 1 and must be released
    DKStringRef string1 = DKNewStringWithCString( "Run, Spot! Run!" );

    // string2 also has a reference count of 1, but must be retained if we
    // want to keep it around for later use
    DKStringRef string2 = DKStringWithCString( "Jane sees Spot run." );
```

