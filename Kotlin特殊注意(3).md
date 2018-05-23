### Nested class巢狀類別
```kotlin
class Outer {
    private val bar: Int = 1
    class Nested {
        fun foo() = 2
    }
}

val o = Outer.Nested().foo() // == 2
```
### Inner class內部類別
內部類別的參照，是來自於外部類別的物件產生
```kotlin
class Outer {
    private val bar: Int = 1
    inner class Nested {
        fun foo() = 2
    }
}

val o = Outer().Nested().foo()
```
### Anonymous inner classes匿名內部類別
匿名內部類別建立之時是採用```object expression```表達式
```kotlin
interface OnClickListener {
    fun onClick(v: V)
}

class V {
}

class SomeView {
    var callback: OnClickListener? = null

    fun setOnClickListener(callback: OnClickListener) {
        this.callback = callback
    }
}

fun main(args: Array<String>) {
    // object關鍵字充當匿名內部類別的實體，後面接冒號來被指派interface或者abstract method的實作
    SomeView().setOnClickListener(object: OnClickListener {

        override fun onClick(v: V) {
        }

    })
}
```

### Enum 基本列舉類型
我們將裡面定義的類型稱為```列舉定義類```
```kotlin
// 沒有建構式
enum class Direction1 {
    NORTH, SOUTH, WEST, EAST
}

// 有建構式
enum class Direction2(val photo: String, var degree: Int) {
    NORTH("http://photo1", 30),
    SOUTH("http://photo2", 40),
    WEST("http://photo3", 20),
    EAST("http://photo4", 50)
}

fun main(args: Array<String>) {
    Direction1.NORTH

    // 50
    Direction2.EAST.degree

    // "http://photo2"
    Direction2.SOUTH.photo
}
```
### Enum 定義成員
若Enum內部有定義任何成員(method或property)，需使用分號與列舉定義類隔開
```kotlin
enum class Direction2(val photo: String, var degree: Int) {
    NORTH("http://photo1", 30),
    SOUTH("http://photo2", 40),
    WEST("http://photo3", 20),
    EAST("http://photo4", 50); // 此處有分號

    fun a() {

    }

    fun b() {

    }
}
```

### Enum 匿名類別
若Enum內有定義抽象方法，每個列舉定義累都需要實作該抽象方法，
我們將實作的區段看作是一個匿名類別
```kotlin
enum class Direction2(val photo: String, var degree: Int) {
    NORTH("http://photo1", 30) {
        override fun abMethod() {
        }
    },
    SOUTH("http://photo2", 40) {
        override fun abMethod() {
        }
    },
    WEST("http://photo3", 20) {
        override fun abMethod() {
        }
    },
    EAST("http://photo4", 50) {
        override fun abMethod() {
        }
    }; // 此處有分號
    
    abstract fun abMethod()
}

fun main(args: Array<String>) {
    
    // access Enum abstract method
    Direction2.NORTH.abMethod()

}
```

### Enum 實作介面
1. Enum可以直接實作多個介面，但有兩個選擇可以實作
1. Enum裡面實作某一介面，可選擇每個Enum的定義類皆實作介面的抽象方法
1. Enum裡面實作某一介面，可選擇直接在該Enum class當下實作介面的抽象方法

以下Enum定義類例子實作介面
```kotlin
import java.util.function.BinaryOperator

enum class SomeEnum: BinaryOperator<Int> {
    // 相加
    PLUS {
        override fun apply(t: Int, u: Int): Int = t + u
    },

    // 相乘
    MULTIPLY {
        override fun apply(t: Int, u: Int): Int =  t * u
    };
}

fun main(args: Array<String>) {
    val a = 13
    val b = 31

    // 44
    println(SomeEnum.PLUS.apply(a, b))

    // 403
    println(SomeEnum.MULTIPLY.apply(a, b))
}
```
以下單純Enum class直接實作介面
```kotlin
import java.util.function.BinaryOperator

enum class SomeEnum: BinaryOperator<Int> {
    // 相加
    PLUS,

    // 相乘
    MULTIPLY;

    override fun apply(t: Int, u: Int): Int = t + u
}

fun main(args: Array<String>) {
    val a = 13
    val b = 31

    // 編譯錯誤 要存取實作的method需要有定義類
    println(SomeEnum.apply(a, b))
    
    // 編譯正確
    // 由此可發現他們同指向apply實作的內容
    // 此實作的method所有定義類皆可呼叫，不屬於某某單一定義類
    // print 44
    println(SomeEnum.PLUS.apply(a, b))

    // 編譯正確
    // 由此可發現他們同指向apply實作的內容
    // 此實作的method所有定義類皆可呼叫，不屬於某某單一定義類
    // print 44
    println(SomeEnum.MULTIPLY.apply(a, b))
}
```
### 列舉與泛型
官方的以下例子是跟泛型做搭配，印出該列舉的定義類
```kotlin

enum class SomeEnum {
    // 相加
    PLUS,

    // 相乘
    MULTIPLY;
}

inline fun <reified T : Enum<T>> printAllValues() {
    // enumValues此為kotlin lib的函式
    print(enumValues<T>().joinToString { it.name })
}

fun main(args: Array<String>) {
    printAllValues<SomeEnum>()
}
```
