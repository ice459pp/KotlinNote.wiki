### Object expressions 物件表示式
1. object關鍵字可視為一個```實體```，主要工作負責接收需要```實作類別的實體```
1. object後面需加上```分號```，後面再指派要實作的類別
1. object冒號之後若有多個類別需實作，需用```逗號```隔開
1. object冒號之後若類別是不需要實作的，也須補上大括號{}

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
    // 且這個ab可以存取A類別或B類別的成員(若有open的話)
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
