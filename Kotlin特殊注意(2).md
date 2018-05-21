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
    
}
```

