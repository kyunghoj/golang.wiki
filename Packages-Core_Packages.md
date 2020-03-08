### Errors

Go has a built-in type for errors that we have already seen (the `error` type). We can create our own errors by using the `New` function in the `errors` package:

```golang
package main

import "errors"

func main() {
    err := errors.New("error message")
}
```

### Containers and Sort

In addition to lists and maps, Go has several more collections available underneath the container package. We'll take a look at the `container/list` package as an example. 

#### List

```golang
package main

import ("fmt" ; "container/list")

func main() {
    var x list.List
    x.PushBack(1)
    x.PushBack(2)
    x.PushBack(3)

    for e := x.Front(); e != nil; e=e.Next() {
        fmt.Println(e.Value.(int))
    }
}
```


#### Sort

