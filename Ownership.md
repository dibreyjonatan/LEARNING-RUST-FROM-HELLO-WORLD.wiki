### Introduction 

The concept of ownership is unique to the rust programming language.
It defines how memory is being managed.

### Three Rules of OwnerShip

1. Each value in Rust has an owner
2. There can only be one owner at a time
3. When the owner goes out of scope, the value will be dropped.

### OWNER 
The owner of a value is the variable or data structure that holds it and is responsible for 
allocating and freeing the memory used to store that data.


## COPY, Deep Copy and move 

let s1= String::from("hello");
let s2=s1 ;

in this case, s1 will be deleted by the compiler and the content of s1 is passed to s2.
So, s2 ***takes ownership of s1***

let s1= String::from("hello");
let s2=s1.clone() ;

in this case s1 and s2 will have thesame value but will have different pointer address.

## Avantages of applying the concept of Ownership

- Dangling pointers
- Double-free
- Memory leaks

## Reference 
In reference we pass the adress of the value or pointer with "&" symbol.

We can have mutable and unmutable reference. that is we can change the value of the pointer or not.

case 1 : unmutable reference 
This code we are calculating the length of the string and we can still use the string along the way because 
we are referencing the string.

let s: String::from("hello");
    let x=pass(&s);

 fn pass( v: &String) -> usize {
     v.len()
 }   


case 2 : mutable reference 

let s : String :: from("hello");
let v: &mut=s ; 

We can have as many as immutable references as we want.

***Warning***: We can only have one mutable reference at a time.
               References should always be valid 