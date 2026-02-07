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

**CHARACTER**

A caracter is an ASCII variable. To declare a caracter variable we do ;

let c : char = 'a' ; 

**BOOLEAN TYPE**

A boolean is a variable that can either be true or false.
To declare a boolean variable we use the keyword bool.

let test : bool = true ; // false 

**Unit Type**
An empty tuple of size 0 byte, used to return "nothing" in expressions or functions.

When a function is voided, it will turn to return a Unit type.
To declare a Unit type variable we do ;*

let z : () = () ;  

***comments*** : () is the unit type and () is the value assigned to z 

**String Data type**

In Rust a string is a datatype, who's memory size can increase and decrease at run time.

example : let s1= String :: from ("hello");
 s1 is a string with initial value of "hello"
 s1 is in fact a pointer in Rust on the heap memory. 
 s1 is a variable that points to the adress of the String stored in the heap.

Concatenation : To concatenate the first arguement must be a string and the second arguement must be a string slice.

example : 
let s : String= "hello".to_string() ; // "hello" is a string slice and it is then converted to string
let s1: &str= &s  // a reference to a string will be infered to a string slice

**String slice**
It is just a view in the string allocated heap.

To get a slice of a string we do this ; consider this example.
let s1= String :: from ("hello");
let part: &str= &s1[1..3] ; // el 
if we print part, the result will be el.

**Arrays**
It is a fixed-size collection of elements of thesame data type stored as coniguous block in stack memory.
Signature of an array is [T ; Length].

To define an array do : let arr: [i32,5]={1,2,3,4,5} 
and we can also do this : let arr0=[1,2,3] 

To acess an element of the array do let x=arr0[2] ; 
we can iterate through an array, and the iterator will give a tuple couple.
example : 
      for (i,v) in a.iter().enumerate()

**Tuple**

Way to stored related pieces of information in a single variable. elements in a tuple can be of different types.
We can even nest tuples.

let t : (u16,i32)= (0,-1);

**Struct**
It is a compound type allowing to group together values of different types into a named data structure.
A structure template will be ; 

struct data{
       x :  bool ;
       y :  i16 ; 
       z : &str 
}

to instanciate a structure we do this ;
 let v : data= data{
       x : true, 
       y: 2,
       z: "hello",
 }

How to access the variables of a structure ?
we use dot.    
example : v.x 
 **enums**

It is a way of defining a type with only one of a possible set of values.
We can only acess one variant of an enum at a time.

example :
enum IpAddr{
       v4(String),
       v6(String),
}

let home = IpAddr :: v4(String :: from("10.10.10.1")) ;
***note*** this enum stores a value.

example :
here they will implicitely have the value 0,1 and 2 
enum Number{
       Zero, //0
       One,  //1
       Two, //2 
}

here they will implicitely have the value 4,5,6
enum Number{
       Zero=4, //0
       One,  //1
       Two, //2 
}

then to call the enum we make ; let x =number :: zero as u8 ;
**example in use**
println!("{}",Number::One as i32 );
println!("{}",Number::Two as i32);
println!("{}",Number::Three as i32);

**Option enum**
Option enum as defined by the standard library.

enum Option<T>{
       None,
       Some(T),
}
T means that it can accept any variable type.

**Vectors**
It is a dynamic array
let v : vec<i32>= vec![1,2,3] ;