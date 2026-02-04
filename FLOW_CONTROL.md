## Introduction
Normal flow of a program: Top to bottom, line by line.
We define which code will be executed and which one will not be executed.

### Conditions
-if/else 
- match 

### Loops

-for /while / loop
- continue / break 

example :
 if x==4 {
    //TODO
 }else{

 }

 for n in 1..100 {

    //TODO
 }

while x < n {

 //TODO
}

//infinite loop

loop{
    //TODO
}

- break can be associated with an expression that will be returned when break is executed.
  example : break x*2 ; 
- Match
  In match, all possible cases must be handled.
 example :
 match x{
    1 => //TODO 
    2 | 3 => //TODO , here 2 or 3 will execute thesame code. 
    _ => // TODO for any other cases
 }


 use of matches!
 it is used to compare two variables exactly where an enum will fail.
 example : matches!(x,1);