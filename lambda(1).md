### 高等函數
意味著一個函數裡面的某參數還有函式的宣告
以下範例
1. defineAge()有一個參數method, 此method回傳String型態
1. 冒號後面(x: Int) -> Int稱為函數型態(function type)
1. (x: Int) -> Int代表此函數型態需要傳入一個參數Int，且回傳參數為Int
1. (x1: Int, x2: Int) -> Int函數型態可以定義多個，也可以不定義像這樣()->Int
1. 如果函數型態回傳是沒有定義型態，Unit不可省略，像是() -> Unit

```kotlin
fun defineAge(method: (x: Int) -> Int): String {
    return ""
}
```

### 學會看function type(lambda基礎)
以下範例
1. (x1: Int) -> Int // 代表此function type需要傳入一個Int，回傳Int
1. Int.(x1: Int) -> Int // 代表此function type可以在Int類別下使用，需要傳入一個Int，回傳Int
1. Int.() -> Int // 代表此function type可以在Int類別下使用，但不需要傳入參數，回傳Int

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