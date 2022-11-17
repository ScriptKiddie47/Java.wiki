Source : https://github.com/ScriptKiddie47/Java/tree/main/Design%20Patterns%20Revisited%20in%20Modern%20Java%20by%20Venkat%20Subramaniam

## Optional: patterns and anti-patterns
Null is a smell
#### Effective Java: Do not return a null, instead return an empty *collection*.
_But what happens when we deal with a single value ?_\
In the past we returned null. Now, we should return `Option<T>`. This saves us from null checks\
Avoid `.get()`, a better name for .get() should have been or `.orElseThrow()`\
When to use optional ?\
* If a method may or may not have a single value as a  result, then use Optional.

When `not` to use optional ?\
* If a method will always have a single value as a result please *donot use* Optional.
* If the result is a collection, then don't use Optional.
* Don't use Optional<T> as a parameter to methods If needed, use overloading instead.
***
