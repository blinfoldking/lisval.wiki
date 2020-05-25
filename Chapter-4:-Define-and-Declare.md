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

# Define
define will transform a pattern into another pattern, defined as lisval as:
```
(def CONDITION RESULT)
```
similar to declare it will automatically transform pattern `CONDITION` into `RESULT` for example:
```
(def (sum L)
  (reduce Acc X (+ Acc X) L))
```
if we happens to find list as bellow
```
(1 2 (sum (1 2 3 4)))
# will transform into
(1 2 10)
```