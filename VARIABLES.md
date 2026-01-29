## **VARIABLE**
A variable is the name we give to a memory space.
In Rust, a variable is declared using let.

example : let x ;

There are two types of variables in Rust 

**UNMUTABLE VARIABLE**

It is a variable which value doesnot change after it has been initialised.

example : let x: i32 = 4 ; 
           x+=1 ;   // the compiler will mark it as an error

**MUTABLE VARIABLE**

It value can change in the program 
it is declared in the following way ;

 **let mut x = 4 ;**

 **SHADOW VARIABLE** 

 In thesame scope, we can redefine a variable 

 example :

 let x = 12 ; 
 /* 

 code 
 */
 let x= 4 ; 

 NB : if a variable was mutable, then define as unmutable, it will then be unmutable, 
  if it was unmutable, then define mutable, it will be mutable.

## DATA TYPES
**INTEGER**
we have signed and unsigned variables
unsigned variables : u8,u16,u32,u64
signed variables : i8,i16,i32,i64

**FLOAT**
we have f32 and f64 
The default floating point for float variables in Rust is f64


Note : u8::MAX will give the maximum number of type u8 
       23_u8 means that 23 is of type u8
       
***Warning*** : Cannot pass value of two different data types
