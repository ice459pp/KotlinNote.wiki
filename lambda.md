### 高等函數
意味著一個函數裡面的某參數還有函式的宣告
以下範例
1. defineAge()有一個參數method後面接著冒號, 此defineAge()回傳String型態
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
1. ((x: Int) -> Int)?) // 代表此條件同上，且function type整體可以為空nullable
1. function type可以賦予一個變數名稱給它，可以用以下範例
```kotlin

fun defineAge(method: s): String {
    return ""
}

typealias s = (x: Int) -> Int

```

### function type的實體
1. function type常常會看到，其實就類似宣告一個函式的定義，但實作的內容交給其他方式去做
1. 概念跟object關鍵字冒號後面承接介面的實體差不多
1. 實作完成等同於拿到實體
1. 能實作的方法有較常碰到的有```lambda表示式(lambda expression)```，另一個是```匿名函式(anonymous function)```
1. 其他方式官方有提到更多細節，例如```Class::method()```的方式或者使用```invoke()```方式，都能拿到實體
1. 匿名函式(anonymous function)跟之前的匿名內部類別又有點不太一樣，
這裡是針對函式型態(function type)

以下範例為官方範例
```kotlin
fun main(args: Array<String>) {
    // 這裏function type為String.(Int) -> String
    // 意思是在String類別裡面可以執行一個Int參數，回傳String
    // 執行相當於"string".function(int)就好比"hello".repeat(3)
    // 這裡的times相當於參數Int, 因為只有一個
    val repeat: String.(Int) -> String = { times -> repeat(times) }
    val twoParameters: (String, Int) -> String = repeat // OK

    // (String, Int) -> String跟repeat的String.(Int) -> String兩個是可以互通的
    // 但(String, Int)是兩個參數String.(Int)是一個參數
    fun runTransformation(f: (String, Int) -> String): String {
        // 因為傳進來的是repeat, 找到repeat實體後 相當於 "hello".repeat(3)
        return f("hello", 3)
    }
    val result = runTransformation(repeat)

    // print "result = hellohellohello"
    println("result = $result")
}
```

### 取得function type的實體後，如何執行實體內容
1. 可以透過實體呼叫invoke()
1. 直接透過實體操作
以下例子為上一個範例改寫
```kotlin
fun main(args: Array<String>) {
    val repeat: String.(Int) -> String = { times -> repeat(times) }
    val twoParameters: (String, Int) -> String = repeat // OK

    fun runTransformation(f: (String, Int) -> String): String {
        return f("hello", 3)
    }
    
    // 等同於val result = runTransformation(repeat)
    // 等同於val result = repeat("hello", 3)
    val result = repeat.invoke("hello", 3)

    // print "result = hellohellohello"
    println("result = $result")
}
```
### lambda表示式
1. 前面提到過，此表示式可以用來表達一個函式型態(function type)的實體
1. lambda表示式實體內容的最後一行，是回傳值function type的回傳值，這很重要
1. lambda表示式可以往回推想function type長什麼樣子
以下範例做練習
```kotlin
// 以下這兩個表示式是等價的, x+y當作回傳值回傳
val sum = { x: Int, y: Int -> x + y }
val sum: (Int, Int) -> Int = { x: Int, y: Int -> x + y }

// 以下m表示式可以等同m1與m2，但m1內部的lambda參數實際上有3個，m2實際上只有2個
val m = {x1: Int, x2: Int, x3: Int -> x1 + x2 - x3}
val m1: (Int, Int, Int) -> Int = m
val m2: Int.(Int, Int) -> Int = m

```
m2還是不懂，再看以下例子
根據m2原本的function type為Int.(Int, Int) -> Int
所以lambda表示式裡面基本上就只有兩個參數在運作
以下三個println做的事情都是等價的，第三個println
可能比較接近原本兩個參數要表達的內容
```kotlin
val m2: Int.(Int, Int) -> Int = {
    x1, x2->
    x1 + x2
}

fun main(args: Array<String>) {
    // 以下編譯執行都是正確且等價的
    println(m2(1, 2, 3))
    println(m2.invoke(1, 2, 3))
    println(1.m2(2, 3))
}

```

若有一考題出了val m2: Int.(Int, Int) -> Int

1. 請問m2的在lambda表示式裡面真正參數有幾個: 答案應該選擇2個。
1. 請問m2(...)點點點裡面應該有幾個參數，答案應該要選3個，自身2個加上外部Int的一個
1. 請問m2.invoke(...)點點點裡面應該有幾個參數，其實答案同上一個

### lambda的最後一個參數
kotlin裡面的function type的lambda實體有個慣例，如果實體的參數為最後一個參數或是只有一個參數，
那麼我們可以把他移動到外部，請見以下例子，四個寫法都是等價的
```kotlin
fun foo(x: Int, m: (Int) -> Int) {

}

fun main(args: Array<String>) {
    foo(1, {i -> 2})

    // 因為只有一個參數 ->指派的符號甚至可以省略
    foo(1, {2})
    
    foo(1) {
        i -> 2
    }
    
    foo(1) {
        2
    }
}
```
以下例子是函式裡面就只有一個function type，那麼省略的可以更多
```kotlin
fun foo(m: (Int) -> Int) {

}

fun main(args: Array<String>) {
    // 以下四個寫法都是等價的
    foo({
        i -> 2
    })

    foo({
        2
    })

    foo {
        i -> 2
    }

    foo {
        2
    }
}
```
如果函式裡面就只有一個function type
此時還可以內部呼叫```it```替代字
表示it就是那個被省略的i
```kotlin
fun foo(m: (Int) -> Unit) {
    m.invoke(2)
}

fun main(args: Array<String>) {
    foo {
        // print 2
        print(it)
    }
}
```

以下根據以上所學的，隨意又舉個例子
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

### 匿名函式anonymous function
1. 匿名函式也可以用來表達一個function type的實體
1. 匿名函式開頭用fun定義，但沒名字
以下範例
```kotlin
fun foo(m: (Int) -> Unit) {
    m.invoke(2)
}

fun main(args: Array<String>) {
    // 我們在foo內部定義了一個匿名函式，也達成了function type的實體
    // 可觀察到fun是沒有名稱的例如fun method(), 這裡是fun()
    foo(fun(x: Int) {
        val result = x + 1
        println(result)
    })
}
```
以下又舉一例，兩句語法做的事情是等價的
```kotlin
val sum: Int.(Int) -> Int = { other -> plus(other) } 
val sum = fun Int.(other: Int): Int = this + other
```
