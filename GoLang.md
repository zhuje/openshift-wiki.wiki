# Golang 
Golang is primarily a backend language for
- creating a backend in web development (webserver) 
- build components in Docker and Kubernetes

# Pass by value vs Pass by reference
By default (if we're not using *dereferencing and &pointers)
- Primitive types are pass-by-value 
- Arrays, Slice, Maps are pass-by-reference 
- Structs are pass-by-value 
**Source**: https://david-yappeter.medium.com/golang-pass-by-value-vs-pass-by-reference-e48aac8b2716

### Operators 
**&** operator -- creates a pointer, gives the memory address 
* operator -- dereferences the pointer, gives the value of what's found at the memory address 

## Primitives 

```
// the parameter must be a pointer 
func Add(x *int){

}

func main(){


}


```
