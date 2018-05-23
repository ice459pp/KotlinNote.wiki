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
若Enum內部有定義任何成員(method或property)，需使用分號與Enum的常數隔開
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
若Enum內有定義抽象方法，每個enum常數都需要實作該抽象方法，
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



