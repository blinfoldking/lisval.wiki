as of now there are two ways of using lisval, using the REPL and source file, source file can be use by calling the lisval binary followed by a path to a `.lv` file in console such as `lisval.exe examples/hello_world.lv`. note that every source file should only contain exactly one list, so if you want to do several operation you must encapsulate it with a list, for example:
```
(
  (print (hello world))
  (print (lisval is awesome))
)
```