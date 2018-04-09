### Немного про обычные ifs
#### Посмотрим сначала во что преобразовывается обычный `if else` 
```kotlin
fun ifElse(x: Int): Int {
    var res = x

    if (x < 10) {
        res = x
    } else {
        res = x / 10
    }

    print(res)
    return res
}
```

```jasmine
0: iload_0
1: istore_1
2: iload_0
3: bipush         10
5: if_icmpge      13
8: iload_0
9: istore_1
10: goto          18
13: iload_0
14: bipush        10
16: idiv
17: istore_1
18: getstatic     #12 // Field java/lang/System.out:Ljava/io/PrintStream;
21: iload_1
22: invokevirtual #18 // Method java/io/PrintStream.print:(I)V
25: iload_1
26: ireturn
```

Посмотрим теперь на control flow graph такого кода:
![if control flow graph](pics/ifs/ifelse.png) 