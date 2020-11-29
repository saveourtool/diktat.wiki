1) Concatenation of Strings instead of Kotlin strings (added)
2) need to put a space after and before braces { x -> x } (kumar to check)
3) creating methods for getters and setters in cases where properties would be more appropriate - is a bad style
4) rules for labeling https://kotlinlang.org/docs/reference/returns.html
5) data classes - suggest to use them (added)
6) Chapter 5: need to add rules related to goto: https://kotlinlang.org/docs/reference/returns.html
7) Do not use !isEmpty - use isNotEmpty instead

8) try not tu use nested and inner classes in your code - WHY NOT??? At least because of this stuff: https://kotlinlang.org/docs/reference/classes.html#calling-the-superclass-implementation


9) Avoid if-null Checks

11) use inline classes (https://kotlinlang.org/docs/reference/inline-classes.html)

12) Companion objects and interfaces.
https://stackoverflow.com/questions/35327443/companion-objects-in-kotlin-interfaces
Usage in interfaces and implementing interfaces

13) Shadowing: Static analysis in Idea does not treat companion object and init blocks as shadowing
```
class BB(var a: String) { // parameters[3]
    init {
        var a = 0 // properties[1]
        a = 5
    }

    companion object {
        var a = 0 // properties[2]
    }

    fun foo(a: Int) { // parameters[4]
        val a = 1 // properties[3]
    }
}
```

14) Check Java Optional used in Kotlin: if Optional is used - then need to have proper construction with Kotlin: like `Optional.orElse(null) ?: {}` or `Optional.orElse(null)?.let {}`

15) there is difference between `.let` and `.also` - static analyzer should check that the proper method is used. For example, if simple "print" is used - then no need for using also - should use let

16) missing rules about `===`

17) missing rules about !(a == 5) - it should be replaced with a != 5

18) Long lambdas should have a parameter name instead of it

19) (not sure) Avoid using Boolean variable names with negative meaning: `isNotError`, conflicts with 7. Need to decide

20)         long x = y = 5 + 5; assignment in assignment

21) simplifivation of logical conditions