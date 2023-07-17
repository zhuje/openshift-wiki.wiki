# Golang 
Golang is primarily a backend language for
- creating a backend in web development (webserver) 
- build components in Docker and Kubernetes

# Variable Declaration 
In Go, `:=` is for declaration + assignment, whereas `=` is for assignment only.<br/>
For example, `var foo int = 10` is the same as `foo := 10`. <br/>

**Source**:[https://stackoverflow.com/questions/17891226/difference-between-and-operators-in-go](https://stackoverflow.com/questions/17891226/difference-between-and-operators-in-go)

# Pass by value vs Pass by reference
By default (if we're not using *dereferencing and &pointers)
- Primitive types are pass-by-value 
- Arrays, Slice, Maps are pass-by-reference 
- Structs are pass-by-value 
**Source**: https://david-yappeter.medium.com/golang-pass-by-value-vs-pass-by-reference-e48aac8b2716

### Operators 
**'&'** operator -- creates a pointer, gives the memory address <br/>
**'*'** operator -- dereferences the pointer, gives the value of what's found at the memory address 

## Primitives 

```
// 'a *int' declare the parameter as a pointer that needs to be dereferenced
func Add(a *int){
     // dereference to get the value at this memory location, then increment 
     *a++ 
}

func main(){
    a := 0 
    
    // send the memory location of 'a' 
    Add(&a) 
     
    // now a = 1 
}

```
