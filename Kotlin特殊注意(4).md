### Object expressions 物件表示式
1. object關鍵字可視為一個```實體```，主要工作負責接收需要```實作類別的實體```
1. object關鍵字也可視為一個```簡單物件```，主要為定義一個任一物件但沒有類別名稱
1. object後面若要接類別需加上```分號```，後面再指派要實作的類別
1. object冒號之後若有多個類別需實作，需用```逗號```隔開
1. object冒號之後若類別是不需要實作的，也須補上大括號{}
1. object可以當作型態來用，要存取object裡面的成員，只限定在local或private

以下例子為正常的類別A
```kotlin
open class A(x: Int) {
    open val y: Int = x
}

fun main(args: Array<String>) {
    // 編譯錯誤 需要加上{}
    val a1: A = object : A(1)
            
    // 編譯正確        
    val a2: A = object : A(1){
        
    }         
}
```

以下例子為介面B
```kotlin
interface B {
    fun foo(): String
}

fun main(args: Array<String>) {
    // 編譯正確
    val b = object: B {
        override fun foo(): String {
            return "some str"
        }
    }
    // print some str
    println(b.foo())

}
```
以下例子為類別A與介面B
```kotlin
open class A(x: Int) {
    open val y: Int = x
}

interface B {
    fun foo(): String
}

fun main(args: Array<String>) {
    // 編譯正確, 冒號後面有多個類別或介面, 需用逗號隔開
    // 且這個ab可以存取A類別或B介面的成員(若有open的話)
    val ab = object: A(1), B {
        override fun foo(): String {
            return "some str"
        }
    }

    // 存取A類別的屬性
    // print "1"
    println(ab.y)

    // 存取B介面的foo()
    // print "some str"
    println(ab.foo())

}
```
有時我們為了方便取得一個物件而不想去定義類別
以下例子
```kotlin
fun main(args: Array<String>) {
    
    // 編譯正確 但無類別名稱
    val book = object {
        val name: String = "Book1"
        val price: Int = 350
    }

    //
    println(book.name)
    println(book.price)

}
```
object當作型態來使用, 由外部存取object型態通常收到的型態會是Any
```kotlin
class A {
    // 編譯正確 此method回傳型態為Int
    fun foo() = 2

    // 編譯正確 同上 此method回傳型態為Int
    fun foo1(): Int = 2

    // 編譯錯誤 此method回傳型態為Int
    fun foo2(): String = 2

    public fun foo3() = object {
        val x: String = "some str"
    }

    fun foo4() = object: B {
        val x: String = "some str"
    }

}

interface B {

}

fun main(args: Array<String>) {
    val a = A()

    if (a.foo() is Int) {
        println("a.foo() return object is Int")
    }

    if (a.foo1() is Int) {
        println("a.foo1() return object is Int")
    }

    if (a.foo3() is Int) {
        println("a.foo3() return object is Int")
    }

    if (a.foo3() is Any) {
        println("a.foo3() return object is Any")
    }

    if (a.foo4() is B) {
        println("a.foo4() return object is B")
    }

}
```

object當作型態, 由內部object內部的成員通常要看可視關鍵字private or public
```kotlin
class A {

    fun foo1() = object {
        val x: String = "print foo1()"
    }

    private fun foo2() = object {
        val x: String = "print foo2()"
    }

    fun foo3() {
        // 編譯失敗 因foo1()未宣告為private，預設public 所以回傳Any
        foo1().x
        
        // foo1()的回傳類型是Any
        println("foo1() is Any : " + "${foo1() is Any}")

        // 編譯正確 因宣告為private 所以回傳的物件可以存取object內的x屬性
        foo2().x

        // foo2()的回傳類型是Any
        println("foo2() is Any : " + "${foo2() is Any}")
    }

}

fun main(args: Array<String>) {
    val a = A()

    a.foo3()
}
```

### Object declarations物件宣告式
1. 物件宣告式可以做為```Singleton```使用
1. 物件宣告式跟物件表達式不同，物件表達式的object可以被指派
1. 物件宣告式初始化在kotlin中屬於```安全執行緒```
1. 物件宣告式不能在local區間使用(例如method的內部)
1. 物件宣告式不能巢狀一個物件宣告式或者```non-inner```的類別
1. 物件宣告式可以在類別內使用，搭配關鍵是companion，這種用法稱為```伴隨物件```

以下例子為Singleton用法：
```kotlin
object A {
    fun registerReceiver() {
        println("register receiver")
    }
    
    fun unregisterReceiver() {
        println("unregister receiver")
    }
}

fun main(args: Array<String>) {
    // 類別直接呼叫
    A.registerReceiver()
    A.unregisterReceiver()
    
}
```
以下範例為Companion object伴隨物件使用
```kotlin
class A {
    companion object Factory {
        fun init() = A()
    }

    fun registerReceiver() {
        println("register receiver")
    }

    fun unregisterReceiver() {
        println("unregister receiver")
    }
}

fun main(args: Array<String>) {
    // 編譯錯誤 非Singleton
    A.registerReceiver()

    // 編譯正確
    val a1 = A.Factory.init()

    // 編譯正確 等價於A.Factory.init()
    val a2 = A.init()
}
```
伴隨物件也有可能沒有名字，以下範例
```kotlin
class A {
    companion object {
        fun init() = A()
    }

    fun registerReceiver() {
        println("register receiver")
    }

    fun unregisterReceiver() {
        println("unregister receiver")
    }
}

fun main(args: Array<String>) {
    // 編譯錯誤 非Singleton
//    A.registerReceiver()

    // 編譯正確 但沒名字的伴隨物件用Companion字取代
    val a1 = A.Companion.init()

    // 編譯正確 等價於A.Companion.init()
    val a2 = A.init()
}
```
伴隨物件內部的成員看似Java的static靜態成員，但實質上他們有各自的物件實體，
而且伴隨物件又回到了```物件表示式第1點```的觀念
物件表示式第一點：object關鍵字可視為一個```實體```，主要工作負責接收需要```實作類別的實體```
只不過加上了companion這個關鍵字罷了
以下例子
```kotlin
class A {

    // 重要觀念是: 這裏其實就看出object接收的實體是B<A>介面，
    // 但又因為有companion關鍵字
    // 所以當A.Companion時就已經取得了B<A>實體
    // 或者A時就已經取得了B<A>實體
    companion object: B<A> {
        override fun getInstance(): A {
            return A()
        }
    }

    fun registerReceiver() {
        println("register receiver")
    }

    fun unregisterReceiver() {
        println("unregister receiver")
    }
}

interface B<T> {
    fun getInstance(): T
}

fun main(args: Array<String>) {

    // print true, B<A>伴隨著A.Companion
    println("${A.Companion is B<A>}")

    // print true, B<A>伴隨著A
    println("${A is B<A>}")

    // 編譯正確
    val a1 = A.Companion.getInstance()

    // 編譯正確 等價於A.Companion.getInstance()
    val a2 = A.getInstance()
}
```

如同剛剛所言，若希望伴隨物件產生的實體不是物件實體而是靜態的
可以宣告關鍵字@JvmStatic