# Everything is a list
Lisval is language where everything is represented as a list. This allow lisval to express any set of problem as close to human language, just like this example below:
```
(
  (dec (apple is cheap)) # declare apple is cheap
  (def (buy X) (X is cheap)) # buy X, return X is cheap
  (buy apple) // will return true
)
```
