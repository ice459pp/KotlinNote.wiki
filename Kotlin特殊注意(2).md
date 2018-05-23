### Data Classes
1. 主要建構式constructor至少要有一參數
1. 參數之前必須宣告val或者var
1. 不能冠上abstract, open, sealed 與inner
1. 意味著該data class不能實作，不能繼承
1. toString(), equals(), hashCode(), copy()這些method只對主建構式的參數有影響
以下舉equals為例：

```kotlin
data class Person(val name: String, val height: Int) {
    var age: Int = 0
}

fun main(args: Array<String>) {
    val person1 = Person("John", 150)
    person1.age = 20
    val person2 = Person("John", 150)
    person1.age = 10

    // true 因為兩人名字跟身高都一樣 但與age無關
    println("person1 == person2: ${person1.equals(person2)}") // 這邊也可以表達成${person1 == person2}


    val person3 = Person("John", 150)
    person3.age = 10
    val person4 = Person("John", 151)
    person4.age = 10

    // false 因為兩人身高參數不一樣 所以就比較方面為不同的數值 但與age無關
    println("person3 == person4: ${person3.equals(person4)}")


    // 複製person 4的資訊給person 5，但person 5的age是多少
    val person5 = person4.copy()

    // 由結果可知copy()只複製了主要建構式的參數， 與Person類別的property沒有關係
    println("person4 == person5: ${person4.equals(person5)}")

    // age = 10
    println("person4 with age ${person4.age}: ${person4}")

    // copy()並未作用於property, 所以age = 0
    println("person5 with age ${person5.age}: ${person5}")

}
```

### Sealed Classes封閉類別
1. 宣告封閉類別可以冠上關鍵字sealed(很類似java的abstract)
1. 封閉類別可以被繼承，意思是可以擁有多個子類別，但所有子類別必須寫在同一個檔案裡
1. sealed關鍵字跟abstract關鍵字並存毫無意義
1. 封閉類別不能實體化
1. 封閉類別預設建構式為private，若有non-private非私有的建構式會發生錯誤
1. 繼承封閉類別的子類別，可以放置任意位置，不需要宣告在同一個檔案裏

```kotlin
sealed class Expr
data class Const(val number: Double) : Expr()
data class Sum(val e1: Expr, val e2: Expr) : Expr()
object NotANumber : Expr()

fun eval(expr: Expr): Double = when(expr) {

    // is Const class
    is Const -> expr.number

    // is Sum class
    is Sum -> eval(expr.e1) + eval(expr.e2)

    // is NotANumber
    NotANumber -> Double.NaN

    // the `else` clause is not required because we've covered all the cases
}

```

### Generics泛型
java與kotlin以下例看差別
```java
package item;

// Java
interface Source<T> {
    T nextT();
}

class A {
    // Java
    void demo(Source<String> strs) {
        Source<Object> o1 = strs; // 編譯錯誤 泛型型態不一致
        Source<String> o2 = strs; // 編譯正確
    }
}
```

```kotlin
// kotlin
interface Source<T> {
    fun nextT(): T
}

fun demo(strs: Source<String>) {
    val o: Source<Any> = strs //編譯錯誤 相當於java的泛型型態不一致
    // 要修正此錯只需在此泛型的定義處宣告out關鍵字
}
```

### Generics泛型 關鍵字out
1. out泛型關鍵字在原文解釋為covariant(協同變化的)
1. 宣告out的泛型，我們稱此泛型為協同變化型態參數(covariant type parameter)
1. 宣告out的泛型，該類別的成員泛型發生的位置是外面(out)，不懂可以看範例
1. 此種泛型可以指派給父類型的泛型
```kotlin
interface Source<out T> {
    // 編譯錯誤 因為泛型T作用的地點必須在成員"外部"
    fun foo1(t: T)

    // 編譯正確 因為泛型T作用的地點在method回傳處，屬於method外部而不屬於method內部
    fun foo2(): T
}

fun demo(strs: Source<CharSequence>) {
    // 編譯錯誤 CharSequence是String的父類別
    val o1: Source<String> = strs

    // 編譯正確 型態一致
    val o2: Source<CharSequence> = strs

    // 編譯正確 CharSequence是Any的子類別
    val o3: Source<Any> = strs
}
```

### Generics泛型 關鍵字in
1. in泛型關鍵字在原文解釋為contravariant(逆向協同變化的)
1. 宣告in的泛型，我們稱此泛型為逆向協同變化型態參數(contravariant type parameter)
1. 宣告in的泛型，該類別的成員泛型發生的位置是內部(in)，不懂可以看範例
1. 此種泛型可以指派給子類型的泛型，有轉型的味道

```kotlin
interface Source<in T> {
    // 編譯正確 因為泛型T作用的地點必須在成員"內部"
    fun foo1(t: T)

    // 編譯錯誤 因為泛型T作用的地點在method回傳處，屬於method外部而不屬於method內部
    fun foo2(): T

    // 編譯錯誤 因為泛型T作用的地點在宣告型態處，屬於屬性外部，屬性似乎沒有內部這回事
    val i: T
}

fun demo(strs: Source<CharSequence>) {
    // 編譯正確 CharSequence是String的父類別，有轉型的概念
    val o1: Source<String> = strs

    // 編譯正確 型態一致
    val o2: Source<CharSequence> = strs

    // 編譯錯誤 CharSequence是Any的子類別
    val o3: Source<Any> = strs
}
```
以下範例為java的<? extends Object>與<? super String>在kotlin中的概念是個什麼樣子

```kotlin
// 這邊的from: Array<out Any>有點相當於<? extends Object>的概念
fun copy(from: Array<out Any>, to: Array<Any>) {
   // ...
}

// 這邊的dest: Array<in String>有點相當於<? super String>的概念
fun fill(dest: Array<in String>, value: String) {
    // ...
}
```

### 泛型的星號表示
看以下例子
```kotlin
open class Base {
}

open class A<out String>: Base() {
}

open class B<out T: String>: A<T>() {
    fun get(): T? {
        return null
    }
}

class C<out T: String>: B<T>() {

}

fun main(args: Array<String>) {
    // 編譯正確
    B<String>().get()

    // 編譯錯誤 Base代入宣告out的泛型必須是String類別本身或者String的子類別
    B<Base>().get()

    // 先看原本的B類別 B<out T: String>, 這裡判斷此C實體是不是B實體,
    // 重點不在判斷實體, 重點在泛型的syntax
    if (C<String>() is B<out String>) {
        println("yes C() is B()")
    }

    // 上面判斷是等價於以下
    if (C<String>() is B<*>) {
        println("yes C() is B()")
    }

}

```
更詳細資訊：
[Star-projections](https://kotlinlang.org/docs/reference/generics.html#star-projections)

### 泛型用在method
以下為官方例子
```kotlin
fun <T> singletonList(item: T): List<T> {
    // ...
}

fun <T> T.basicToString() : String {  // 附加函式
    // ...
}
```

自我舉例
```kotlin
class A {
    fun<T> foo(i: T): String {
        return i.toString()
    }
}

fun main(args: Array<String>) {
    // 完整呼叫方式
    A().foo<Int>(1)
    
    // <Int>可省略 因為foo(i: T)的T編譯器就已經知道他是Int
    A().foo(1)
}
```
