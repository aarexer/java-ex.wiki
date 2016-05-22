## About
Let's imagine the situation:
We write some code on Java, everything is good and we want to use classes with checked exceptions and our classes use some resources.
For example `OutputStream` or `InputStream`

And how we can work with it? Let's discuss.

## Bad code
### Situation zero
We often work with resources, for example(we use throws in method signature):
```java
public void example() throws IOException {
OutputStream stream = new OutputStream();
//do some work with stream
stream.close();
}
```
And it's very, very bad code. Yes, we close our resource in the end of try-block, but! if we have `Exception` before our close - we lost our resorce, we don't close it!

### Situation one
We understand our problem and use finally-block for closing our resource.
As we know - we always do finally-block, and if smth happens - we close our resource. We still use throws in method signature.
```java
public void example() throws IOException {
OutputStream stream = null;
try{
OutputStream stream = new OutputStream();
//do some work with stream
} finally {
  stream.close();
}
}
```
And it's still very bad. Why? Cause if we have exception while we close our resource - we have another problem, we will lost our exception in try-block! And example() should have IOException in finally. But we have two exceptions - in try section and in finally section when we close resource.

### Situation two
