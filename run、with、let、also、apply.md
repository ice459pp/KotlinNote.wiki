將以下xxx替換成不同的運算關鍵字
以下是物件直接呼叫run、let、also、apply
```kotlin
class MyClass {
    fun test() {
        val str: String = "Boss"
        val result = str.xxx {
             print(this) // 接收者
             print(it) // 参数
             69 //返回值
        }
        print(result)
    }
}
```

以下是with
```kotlin
class MyClass {
    fun test() {
        val str: String = "Boss"
        val result = with(str) {
             print(this) // 接收者
            // print(it) // 参数
            69 //区间返回值
        }
        print(result)
    }
}
```

以下是run()
```kotlin
class MyClass {    
    fun test() {        
          val str: String = "Boss"        
          val result = run  {            
             print(this) // 接收者            
             // print(it) // 参数            
             69 //区间返回值        
           }         
           print(result)    
    }
}
```

method name
接收
傳參
返回

T.let()
this@Myclass
String( "Boss" )
Int( 69 )


T.run()
String( "Boss" )
编译错误
Int( 69 )


run()
this@Myclass
编译错误
Int( 69 )


with(T)
String( "Boss" )
编译错误
Int( 69 )


T.apply()
String( "Boss" )
编译错误
String( "Boss" )


T.also()
this@Myclass
String( "Boss" )
String( "Boss" )


