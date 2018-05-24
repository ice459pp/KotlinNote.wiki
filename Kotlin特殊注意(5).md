### Java Delegation委派機制 在Kotlin中怎麼呈現
一個介面的內部成員或者抽象類別的抽象方法，可以委派給其他類別去實作
以下例子舉例Android畫面上view中的setOnClickListener
```kotlin
interface OnClickListener {
    fun onClick()
}

class ListenerImp: OnClickListener {
    override fun onClick() {
        println("onClick() trigger")
    }
}

class View(l: OnClickListener) {
    private var listener: OnClickListener = l

    fun triggerClick() {
        listener.onClick()
    }
}

fun main(args: Array<String>) {
    val baseImp = ListenerImp()
    // 這裡的View(listener)有點像是Android的View.setOnClickListener(listener)
    // triggerClick()在這裡模擬點擊時觸發該onClick() method
    // 介面OnClickListener的onClick委派給View的triggerClick()去執行
    View(baseImp).triggerClick()
}
```
以上的例子也可以等價於以下例子，只是不用再宣告新的類別來實作介面
```kotlin
interface OnClickListener {
    fun onClick()
}

// ListenerImp類別刪除

class View(l: OnClickListener) {
    private var listener: OnClickListener = l

    fun triggerClick() {
        listener.onClick()
    }
}

fun main(args: Array<String>) {
    // 透過匿名內部類別object關鍵字取得OnClickListener的實體
    View(object : OnClickListener {
        override fun onClick() {
            println("onClick() trigger")
        }

    }).triggerClick()
}
```
以上例子也等價於以下例子
```kotlin
interface OnClickListener {
    fun onClick()
}

class View(l: OnClickListener) {
    private var listener: OnClickListener = l

    fun triggerClick() {
        listener.onClick()
    }
}

fun main(args: Array<String>) {
    // 這邊也可以用參數來接OnClickListener的實體，如果object關鍵字有讀懂的話
    val o = object: OnClickListener {
        override fun onClick() {
            println("onClick() trigger")
        }
    }
    View(o).triggerClick()
}
```
以上例子也等價於以下例子
kotlin中的```by```關鍵字，委派時常用到
```kotlin
interface OnClickListener {
    fun onClick()
}

class ListenerImp: OnClickListener {
    override fun onClick() {
        println("onClick() trigger")
    }
}

// 透過by關鍵字 這樣子的寫法 代表委派給View類別處理
class View(l: OnClickListener): OnClickListener by l

fun main(args: Array<String>) {
    val baseImp = ListenerImp()
    // 既然OnClickListener委派給View, View可直接存取介面的成員
    View(baseImp).onClick()
}
```
以上例子也等於以下例子，加上object的用法而已
```kotlin
interface OnClickListener {
    fun onClick()
}

// 透過by關鍵字 這樣子的寫法 代表委派給View類別處理
class View(l: OnClickListener): OnClickListener by l

fun main(args: Array<String>) {
    // 透過object達到內部類別的實作
    val baseImp = object: OnClickListener {
        override fun onClick() {
            println("onClick() trigger")
        }
    }
    // 既然OnClickListener委派給View, View可直接存取介面的成員
    View(baseImp).onClick()
}
```