1) Name shadowing can cause following issues. There should be no shadowing.

infinite loop:
```
fun main() {
        var x = 0
        while (x < 10) {
            var x = 0
            x++
        }
}
```

bugs in logic:
```
class A {
    val myVariable = "hello"
    fun foo() {
        val myVariable = "hi"
        println(myVariable)
    }
}
```

2. [run blocking](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/run-blocking.html)
Some people occasionally use runBlocking coroutine in asynchronous code. We need to have a warning for it



