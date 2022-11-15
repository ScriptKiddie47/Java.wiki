## Optional: patterns and anti-patterns
Null is a smell
#### Effective Java: Do not return a null, instead return an empty *collection*.
_But what happens when we deal with a single value ?_\
In the past we returned null. Now, we should return `Option<T>`. This saves us from null checks
Avoid `.get()`
Scenario's to use optional ?

***
