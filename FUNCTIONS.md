## INTRODUCTION
A function is a block of code that taks in an input and produces an output.
In rust, we **must** define each data types of the input.
We **must** need to define the expected output of the fonction.

example 1

fn test(a : i32, b: i32) -> i32 {
    // TODO
}

example 2


fn test(a : i32, b: i32) -> i32 {
    // TODO ; 
}

***comments*** 
example 1 and 2 do exactly thesame thing but they are different.
example 1 returns an expression while example 2 returns a value

the return type is indicated by -> followed with it's type. If no return type is mentionned, the default return type is the Unit type.


## Diverging functions

We can write a function that crashes immediately when a value is not expected.
we use the key function "panic!( text )"

### Switch case in rust 
The switch case in rust is implemented using match.

example 
 match b {
    1 => T{ODO}, 
    2 => {TODO}
 } ; 

 