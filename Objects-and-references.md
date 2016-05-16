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
Another references in `java.lang.ref` .

Objects created through SoftReference, will be collected if the JVM requires memory. That is, there is a guarantee that all the soft reference objects will be collected before the JVM will throw an OutOfMemoryError. SoftReference often used for caches that require more memory.

WeakReference does not save an object from the finalization, even if there is enough free memory. Once the object is not to remain soft and strong links, it can be finalized. Used for caches and to create a chain of interconnected objects.

Objects created through PhantomReference, destroyed when the GC is determined that the object references are released. This type of link is used as an alternative to finalize (for more flexible resource release).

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

##### Instanceof operator
It's very important operator for detecting type of Object. If we have `variable = null` - the result of `variable instance of Type` will be `false`. And another important moment -  `childObjectClass instanceof parentObjectClass` will be `true`. Cause instanceOf - it's a inheritance `is a`.

##### Comparison
Only thing which you should know - that if objects which we try to compare have another types - one operand must be present to another, otherwise we can't compile this code.

##### References in methods
When we call method we copy object reference;
That's why we have two links in //2. And we can change our object in method - cause we have reference to him.
```java
class Example {

public void methodM() {
MyExampleClass c = new MyExampleClass();
method(c);
}

public void method(MyExampleClass myClass) {
//2
//some work
}

class MyExampleClass {
int x;
}
}
```
Be careful with it.
If we have final in method - we simply can't change our reference, we can't assign another object for this ref.
But we still can change our object!

