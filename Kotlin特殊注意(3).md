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

### Enum 列舉類型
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
