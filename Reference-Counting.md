Reference counting works almost exactly like pre-ARC reference counting in Objective-C. You retain objects with `DKRetain`, release them with `DKRelease` and add them to the current autorelease pool with `DKAutorelease`.

```C
   // Allocate and intialize a new string -- the reference count starts at 1
   DKStringRef myString = DKNewStringWithCString( "Look Jane, see spot." );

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
    DKStringRef string1 = DKNewString( "See Spot run." );

    // string2 also has a reference count of 1, but must be retained if we
    // want to keep it around for later use
    DKStringRef string2 = DKString( "Run, Spot! Run!" );
```

