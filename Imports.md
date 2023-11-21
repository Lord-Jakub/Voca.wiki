# Imports in Voca

## Example:
./libs/add.v:
```go
func Add(i1,i2){
    var i = i1+i2
    return i
}
```

main.v:
```go
import "add"

func main(){
   print add.Add(6,2)
}
```

**Now let's break down the code:**
* You import other file from libs folder in folder with voca interpreter
* Use functions in form `lib.func()`