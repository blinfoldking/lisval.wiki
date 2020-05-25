# Everything is a list
Lisval is language where everything is represented as a list. This allow lisval to express any set of problem as close to human language, just like this example below:
```
(
  (dec (apple is cheap)) # declare apple is cheap
  (def (buy X) (X is cheap)) # buy X, return X is cheap
  (buy apple) // will return true
)
```
## Pattern oriented
when reading a list, lisval will try to recognise previously defined pattern and try to evaluated it into a predefined form
for example we have prebuilt `(+ L R)` pattern already defined. this pattern will return the addition of both L and R variables, if this pattern were to be include in a list such as bellow
```
(1 2 (+ 3 4))
```
this list will be evaluated into
```
(1 2 7)
```