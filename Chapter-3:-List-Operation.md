# Map
use to transform every item of a list into another form, it is defined as:
```
(map INPUT_PATTERN RESULT_PATTERN LIST_INPUT)
```
where `INPUT_PATTERN` variable is the original form of every item in `LIST_INPUT`.
`RESULT_PATTERN` is the new pattern that will be returning,
and `LIST_INPUT` is the list we want to transform.  
example:
```
(map (X Y) (+ X Y) ((1 1) (2 2) (3 3)))
```
that expression will be evaluate into
```
(2 4 6)
```

# Filter
use to remove items that don't follow a certain pattern, it is defined as:
```
(filter INPUT_PATTERN FILTER_PATTERN LIST_INPUT)
```
where `INPUT_PATTERN` is pattern of each element in `LIST_INPUT`.
if `FILTER_PATTERN` return true for an item, that item will not be removed,
and `LIST_INPUT` is the list we want to filter.
example:
```
(filter X (= X 1) (1 2 3 4))
```
that expression will return:
```
(1)
```