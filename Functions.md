## Declarations:
In Voce, functions are declared using the keyword `func`, followed by the function name and its parameters in parentheses. The code is then in compound brackets - e.g.:
```go
func foo(x, y){
//foo code
}
```
the function is then called `foo(x,y)`.

**The function can also return a value:**
```go
func Add(x, y){
return x+y
}
var added = Add(x,y)
```

## Built-in functions:
- `Read()` - returns _input_ from the console
- `Random(min, max)` returns a _random number_ between two numbers.
- `ln(x)` - returns the _natural logarithm_ of x
- `exp(x)` - returns the _exponential_ of x