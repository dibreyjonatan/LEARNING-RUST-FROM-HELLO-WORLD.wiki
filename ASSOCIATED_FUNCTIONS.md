 ## Definition

 An associated function is a function that is associated with a struct or an enum,
 but doesnot take an instance as it's first parameter.
 It is called using the name of the type, not an instance of it.
 It returns a struct ***object*** when it is called.
 Often used as a constructor for struct and enums.

 ## Example

 struct Rectangle{
    width : i32,
    height : i32,
}

impl Rectangle{
    fn new (width : i32, height : i32 ) -> Rectangle{
        Rectangle{
            width,
            height,
        }
    }
}

### How to use it 
 fn main(){

    let rec : Rectangle = Rectangle :: new(5,10) ;
    println!("aire : {}",rec.area()) ;
 }
