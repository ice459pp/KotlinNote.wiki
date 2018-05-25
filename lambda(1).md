```kotlin
fun main(args: Array<String>) {
    val user = User("Jeff")
    val result = user.defineAge {
         ->
        // 最後一行 會自動回傳給method()
         24
    }

    // Jeff is 24 years old.
    println(result)

}

class User(val name: String) {
    fun defineAge(method: () -> Int): String {
        println("execute method1")

        // 在這裡觸發method
        return "${this.name} is ${method()} years old."
    }
}
```