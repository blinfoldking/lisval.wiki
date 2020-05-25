# Item
Item is the smallest form of data in lisval. there are several type of item
## Atom
atom type is a combination of alphabetical, numeric and special symbol, that start with a **lowercase** alphabet character
example:
```
this-is-an-atom
this
is
an
atom
thisisan4tom
```
## Boolean
an item type that could only be `true` or `false`
## Number
an item to represent a number (currently only unsigned integer were supported)
## Variable
similar to Atom, it is a combination a alphabetical, numeric and special symbol. but start with an **uppercase** character. Variable is a placeholder item, thus it will not be evaluated by default unless it can be match and replace by other type.
# List
List is a collection of Item or another list, if possible a list will try to evaluate its children into other form previously defined if there's no pattern to be match it will retain its original form. every list must start with a '(' and a ')'.