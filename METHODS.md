## Definition

It is a function that is associated with a particular type or struct.
It takes parameters and returns a value.

It is implemented through an implementation 'impl' block.

### Example
struct Rectangle{
    width : i32,
    height : i32,
}

impl Rectangle{
    fn area(&self) -> i32 {
        self.width*self.height 
    }
}

### How to use it 
 fn main(){

    let rec=Rectangle{
        width : 2 ,
        height : 4,
    } ; 
    println!("aire : {}",rec.area()) ;
 }

 