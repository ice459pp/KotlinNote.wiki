### (Late-Initialized) Properties and Variables
```kotlin
open class Book(name: String = "") {
    lateinit var str1: String? // 編譯失敗 不可加?
    lateinit var str2: String // 編譯正確
    lateinit val str3: String // 編譯失敗 不可搭配val
    lateinit var i: Int = 3 // 編譯失敗 不可為原始型態
    // (Int, Float, Boolean...等等 String與其他物件非原始型態)
}
```

### (Interfaces) Resolving overriding conflicts
```kotlin
interface A {
    fun foo() { print("A") }
    fun bar()
}

interface B {
    fun foo() { print("B") }
    fun bar() { print("bar") }
}

class C : A {
    override fun bar() { print("bar") }
}

class D : A, B {
    // runtime時 這foo()是屬於class A與class B的
    override fun foo() {
        super<A>.foo()  // 指定執行呼叫classA的foo()
        super<B>.foo()  // 指定執行呼叫classB的foo()
    }

    override fun bar() {
        super<B>.bar()
    }
}
```
### (Interfaces) Properties in Interfaces
```kotlin
interface MyInterface {
    val prop: Int // abstract

    // 不可與backing field操作(field關鍵字)
    val propertyWithImplementation: String
        get() = "foo"

    // 與Java不同 method可以包含內容
    fun foo() {
        print(prop)
    }
}
```
### Visibility Modifiers
1. public, protected, internal, private
1. 函式, 屬性, 類別, 物件和介面都可以被定義在"top-level最上層", 意思是直接宣告在package層級
1. protected不能宣告在 "top-level"
```kotlin

protected val prop: Int = 3  // 編譯錯誤 protected不能宣告在top-level層

fun main(args: Array<String>) {

}
```
1. 如果要為主要建構式冠上Visibility Modifiers，需要明確宣告constructor關鍵字
1. local的變數不能冠上Visibility Modifiers
