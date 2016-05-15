There is some information about objects and references in Java which i know. Try to sum up.

###What we know about this theme?
First of all as we can read in Java specification:
>An object is a class instance or an array.
>
>The reference values (often just references) are pointers to these objects, and a special null reference, which refers to no object.

There several types of references we have in Java:
* strong reference
* soft reference
* weak reference
* phantom reference

When we use `new` - we use `strong` references.

###What we can do with strong references?
* Assignment.
* Access to the object fields
* Calling methods
* Operation typecast
* String concatenation ('+' operator)
* Checking belonging to a particular type - the instanceof operator
* Comparison operators links - '==' and '=!'
* Conditional operator ? :

##### Assignment
Every object has a counter of own references. When we assignn new reference on object - we increase the counter. When we replace reference to the another object or assign `null` - we decrease counter. When object doesn't has any references - it is available for garbage collection.
And object type is controlled by reference. This is done at `compile time`.

Next interesting moment is `String concatenation`.
##### String concatenation
Concat operator requires that at least one operand should be String. If it's true - operator converts the second operand by `toString()` method(if the reference is `null` or toString() returns `null` - we work with String `"null"`) and after that we create new String object with result of concatination.

###### Instanceof operator
It's very important operator.

//todo