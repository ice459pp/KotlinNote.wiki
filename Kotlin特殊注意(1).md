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

### (Interfaces) 改寫衝突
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
### (Interfaces) 介面中的屬性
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
### Visibility Modifiers可視關鍵字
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

### (Extensions)Extension Functions附加函式或者附加屬性
```kotlin
fun MutableList<Int>.swap(index1: Int, index2: Int) {
    val tmp = this[index1] // 'this' corresponds to the list
    this[index1] = this[index2]
    this[index2] = tmp
}

val l = mutableListOf(1, 2, 3)
l.swap(0, 2) // 'this' inside 'swap()' will hold the value of 'l'
```

### (Extensions) Extensions are resolved statically
在此要強調的是(extensions附加函式)是靜態分派(dispatched statically), 以下原文解釋靜態分派
```
We would like to emphasize that extension functions are dispatched statically, 
i.e. they are not virtual by receiver type. 
This means that the extension function being called is determined 
by the type of the expression on which the function is invoked, 
not by the type of the result of evaluating that expression at runtime.
```
意思是附加method在被呼叫時看的是```表示式的型態```, 而不是看runtime時預估的結果型態。
```kotlin
open class C

class D: C()

fun C.foo() = "c"

fun D.foo() = "d"

fun printFoo(c: C) {
    println(c.foo())
}

fun main(args: Array<String>) {
    printFoo(D()) // 結果印出C類別裡的 "c"
}

```

### (Extensions) member conflict
若類別內有一method名稱與附加method名稱一樣，在外部呼叫時會先以該類別內的method優先執行。
以下為例

```kotlin
class C {
    fun foo() { println("foo() in class C") }
}

fun C.foo() { println("foo() by extension") }

fun main(args: Array<String>) {
    C().foo()  // 印出"foo() in class C"
}
```

### (Extensions) Nullable Receiver
附加method的接收型態可為空 
以下為例
```kotlin
fun Any?.toString(): String {
    if (this == null) return "null"
    // after the null check, 'this' is autocast to a non-null type, so the toString() below
    // resolves to the member function of the Any class
    return toString()
}
```

### (Extensions) Extension Properties附加屬性
1. 初始化只能靠getter或者setter來完成，不能用"="直接指派
1. 不能操作backing field(backing field能在一般類別內操作，但附加屬性並非在類別內，故沒有所謂的backing field)

```kotlin
class A {
}

var A.p1: Int = 0 // 編譯錯誤 var附加屬性不允許指派方式初始化
val A.p2: Int = 0 // 編譯錯誤 val附加屬性不允許指派方式初始化

val A.p3: Int
    get() = field + 1 // 編譯錯誤 此處不允許與backing field操作

val A.p4: Int
    get() = 0 // 編譯正確 val附加屬性

var A.p5: Int
    get() = 0
    set(value) {1}  // 編譯正確 此處setter必須宣告 因為var開頭沒有加?都必須有初始化動作

// 以List栗子為例
val <T> List<T>.lastIndex: Int
    get() = size - 1 // 編譯正確 但此處不允許與backing field操作
```

### (Extensions) Companion Object伴隨物件關鍵字
類別內部有宣告companion object, 也可以為此定義附加method或者property
```kotlin
class A {
    // 要存取companion關鍵字為大寫A.Companion
    companion object {
    }
}

fun A.Companion.foo() {
    println("I am foo()")
}

val A.Companion.p
    get() = 1

fun main(args: Array<String>) {
    A.foo() // 宣告companion的method可透過類別名稱直接呼叫
}
```
### (Extensions)Dispatch Receiver與Extension Receiver
原文
```
Inside a class, you can declare extensions for another class. 
Inside such an extension, there are multiple implicit receivers - 
objects members of which can be accessed without a qualifier. 
The instance of the class in which the extension is declared is called dispatch receiver, 
and the instance of the receiver type of the extension method is called extension receiver.
```
定義如下，假設C類別有一個foo()附加method，foo()的receiver type是類別D。
1. dispatch receiver是一個類別C的實體，但這個類別C內部有宣告一個附加method foo()，即可稱這個C的實體為dispatch receiver。
1. extension receiver是一個根據附加method foo()上掛著類別D的實體，即可稱這個D的實體為extension receiver。

舉個例子
```kotlin
class D {
    fun bar() { ... }
}

class C {
    fun baz() { ... }

    fun D.foo() {
        bar()   // calls D.bar
        baz()   // calls C.baz
    }

    fun caller(d: D) {
        d.foo()   // call the extension function
    }
}
```

若成員有衝突，如method相衝突，會先以dispatch receiver的實體為優先。
舉個例子
```kotlin
class D {
}

class C {
    fun D.foo() {
        toString()         // calls D.toString()
        this@C.toString()  // calls C.toString()
    }
}
```

### (Extensions) 附加method也可以繼承
```kotlin
open class D {
}

class D1 : D() {
}

open class C {
    open fun D.foo() {
        println("D.foo in C")
    }

    open fun D1.foo() {
        println("D1.foo in C")
    }

    fun caller(d: D) {
        d.foo()   // call the extension function
    }
}

class C1 : C() {
    override fun D.foo() {
        println("D.foo in C1")
    }

    override fun D1.foo() {
        println("D1.foo in C1")
    }
}

fun main(args: Array<String>) {
    C().caller(D())   // prints "D.foo in C"
    C1().caller(D())  // prints "D.foo in C1" - dispatch receiver is resolved virtually
    C().caller(D1())  // prints "D.foo in C" - extension receiver is resolved statically
}
```