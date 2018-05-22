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
