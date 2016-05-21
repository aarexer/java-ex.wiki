## About
Let's imagine the situation:
We write some code on Java, everything is good and we want to use classes with checked exceptions and our classes use some resources.
For example `OutputStream` or `InputStream`

And how we can work with it? Let's discuss.

## Bad code
### Situation one
We often work with resources, for example:
```java
OutputStream stream = null;
try{
OutputStream stream = new OutputStream();
//do some work with stream
stream.close();
} catch (IOException ex) {
ex.printStackTrace();
}
```
And it's very, very bad code. Yes, we close our resource in the end of try-block, but! if we have `Exception` before our close - we lost our resorce, we don't close it!

### Situation two
We understand problem in `situation one` and want to use try-catch-finally:

//todo