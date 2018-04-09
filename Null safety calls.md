### Немного про null safety calls
#### Во что преобразовывается обычный `if (b != null)`
```kotlin

fun ifNull2(b: String?): Int {
    return if (b != null) {
        b.length
    } else {
        -1
    }
}
```  
```jasmin
0: aload_0
1: ifnull        11
4: aload_0
5: invokevirtual # Method java/lang/String.length:()I
8: goto          12
11: iconst_m1
12: ireturn
```

#### Во что преобразовываются конструкции вида `b?.length?:-1`
```kotlin
fun ifNull1(b: String?): Int {
    return b?.length ?: -1
}
```

```jasmin
0: aload_0
1: dup
2: ifnull        11
5: invokevirtual # Method java/lang/String.length:()I
8: goto          13
11: pop
12: iconst_m1
13: ireturn
```

Код, очевидно, делает одно и тоже, но во втором случае появляется `dup` и `pop`, что в общем-то логично: в момент написания `?.` мы точно знаем, что объект, участвующий в `if (obj != null)` будет использован в теле, поэтому делаем это так:
- `dup` дублирует top стека
- над первым значением мы выполним `ifnull`
- у второго либо `invokevirtual`, либо просто выкинем его с помощью `pop`

Обычная проверка в `if` не знает будут ли использованы объекты, которые участвовали в условии, внутри блока, поэтому предполагается, что `if ` не будет никогда использовать `dup`, это делается только при null-safety call.

#### Control flow graph `b?.length?:-1`
![Control flow graph для `b?.length?:-1`](pics/null_saety1_fix.png)

#### Теперь посмотрим на код вида `b?.<method_returning_String?>()?.length ?: 10`
Простенький класс для проверки
```kotlin
class Twice {
    fun test(): String? {
        return null
    }
}
```

```kotlin
fun ifNull3(twice: Twice?) {
    val res  = twice?.test()?.length ?: 10
    print(res)
}
```

```jasmin
0: aload_0
1: dup
2: ifnull        18
5: invokevirtual #15                 // Method samples/Twice.test:()Ljava/lang/String;
8: dup
9: ifnull        18
12: invokevirtual #21                 // Method java/lang/String.length:()I
15: goto          21
18: pop
19: bipush        10
21: istore_1
22: getstatic     #27                 // Field java/lang/System.out:Ljava/io/PrintStream;
25: iload_1
26: invokevirtual #33                 // Method java/io/PrintStream.print:(I)V
29: return
```

#### Control flow graph `b?.<method_returning_String?>()?.length ?: 10`
![Control flow graph `b?.<method_returning_String?>()?.length ?: 10`](pics/complicated_null_safety.png)

#### Ну а теперь самое сладкое:
![sweeet](pics/null_safety_sweet.png)

#### А вот теперь не очень сладкое:
```kotlin
fun ifNull() {
    val twice: Twice? = Twice()
    val res  = twice?.test()?.length ?: 10
    print(res)
}
```
```jasmin
0: new           #8                  // class samples/Twice
3: dup
4: invokespecial #11                 // Method samples/Twice."<init>":()V
7: astore_0
8: aload_0
9: invokevirtual #15                 // Method samples/Twice.test:()Ljava/lang/String;
12: dup
13: ifnull        22
16: invokevirtual #21                 // Method java/lang/String.length:()I
19: goto          25
22: pop
23: bipush        10
25: istore_1
26: getstatic     #27                 // Field java/lang/System.out:Ljava/io/PrintStream;
29: iload_1
30: invokevirtual #33                 // Method java/io/PrintStream.print:(I)V
33: return
```
Или проще control flow graph:

![not sweet](pics/null_safety_not_sweet.png)


