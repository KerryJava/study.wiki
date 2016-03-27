go test -run=TestConcurrent -race -v gopl.io/ch9/memo1
***

```
ch := make(chan int, 1)

for i := 0; i < 10; i++ {
    select {
    case x := <-ch:
        fmt.Println(x) // "0" "2" "4" "6" "8"
    case ch <- i:
    }
}
```
如果buffer大于1，那么由于select是随机执行的，所以结果不可知
***