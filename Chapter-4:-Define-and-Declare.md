By nature lisval doesn't have a way to use and declare a function, but instead there are ways to define a pattern that will translate into another pattern

# Declare
declare operation, defined in lisval as:
```
(dec PATTERN)
```
will declare pattern that will always translate to true  
example:
```
(declare (lisval is-awesome))
```
by declaring `(lisval is-awesome)` everytime we see that pattern anywhere it will automatically transform into `true`.  
```
(and true (lisval is-awesome))
# will transform into
(and true true)
# will transform into
true
```