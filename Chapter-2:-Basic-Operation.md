## Math Operation
`(+ L R)` will return addition of L and R, ex `(+ 1 1)` will return `2`  
`(- L R)` will return subtraction of L and R, ex `(- 1 1)` will return `0`  
`(/ L R)` will return division of L and R ex, `(/ 2 2)` will return `1`  
`(* L R)` will return multiplication of L and R, ex `(* 2 1)` will return `2`  

## Boolean Operation
`(and L R)` will return true if both L and R were true and false otherwise, ex `(and true true)` will return `true`  
`(or L R)` will return true if either L or R were true and false if both were false, ex `(or true false)` will return `true`  
`(= L R)` will return true if both L and R have a same value (currently cant compare between list), ex `(= 1 1)` will return `true`  
`(not X)` will return the opposite of X boolean value, ex `(not (= 1 1))` will return `false`