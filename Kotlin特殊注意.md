### Late-Initialized Properties and Variables
```kotlin
open class Book(name: String = "") {
    lateinit var str1: String? // 編譯失敗 不可加?
    lateinit var str2: String // 編譯正確
    lateinit val str3: String // 編譯失敗 不可搭配val
    lateinit var i: Int = 3 // 編譯失敗 不可為原始型態
    // (Int, Float, Boolean...等等 String與其他物件非原始型態)
}
```


