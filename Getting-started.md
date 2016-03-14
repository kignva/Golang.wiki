## Getting started

hello world go source code


```go
package main

import "fmt"

func main() {
	fmt.Printf("hello, world\n")
}

```

To run enter the following command

```
  #go run hello.go
```

Go Package:

```go
   package library

   func Reverse(s string) string {
	r := []rune(s)
	for i,j := 0, len(r)-1; i< len(r)/2; i,j = i+1, j-1 {
		r[i],r[j] = r[j], r[i]
	}
	return string(r)
}
```

Build package:
From source folder run
```
  #go build
```

Install package:
From source folder run
```
  #go install
```
If the success go add the package under pkg/arch/project...