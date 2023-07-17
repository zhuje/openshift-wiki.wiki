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
<br/>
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

## Arrays, Slices, Maps 
```
func MapFunc(val map[string]interface{}) {
	val["this is a new value"] = 100
}

func main() {
	// Slices
	var arrInt []int = []int{1, 2, 3, 4, 5}
	var sliceInt = arrInt[3:]
	sliceInt[0] = 10
        // arrInt = {1, 2, 3, 10, 5}
        // sliceInt = {10,5}

	// MAP
	var emptyMap = make(map[string]interface{})
	MapFunc(emptyMap)
        // emptyMap = map[this is a new value:100]
}

```



## Struct 
```
type StructVal struct {
   IntVal: int 
} 

func (s StructVal) AddPtr() {
	s.IntVal++
}


func (s *StructVal) AddPtr() {
	s.IntVal++
}

func main(){
    init := StructVal{
       IntVal: 0 
    } 

    init.Add() // init = 0 
    init.AddPtr() // init = 1 
}
```
