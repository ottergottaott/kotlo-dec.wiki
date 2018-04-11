### Взглянем теперь, во что преобразовывается следующий код
```kotlin
fun simpleWhile() {
    var i: Int = 0
    while (i < 10) {
        i += 1
    }

    println(i)
}
```
Байткод следующий:

```jasmine
0: iconst_0
1: istore_0
2: iload_0
3: bipush        10
5: if_icmpge     15
8: iload_0
9: iconst_1
10: iadd
11: istore_0
12: goto          2
15: getstatic     #12 // Field java/lang/System.out:Ljava/io/PrintStream;
18: iload_0
19: invokevirtual #18 // Method java/io/PrintStream.println:(I)V
22: return
```

#### Control flow graph:

![While control flow graph](pics/whiles/simplewhile.png)

Сравним с обычнным `if` без ветки `else`:

![ifbody](pics/ifs/ifbody_colored.png) 

Замечаем, что они очень похожи но отличаются только в одном: **`goto` в теле `while` ссылается на начало условия**