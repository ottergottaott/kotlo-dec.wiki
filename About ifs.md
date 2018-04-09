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
Здесь зеленым цветом отмечена основная ветка `if`, а красным — `else`

![if control flow graph](pics/ifs/ifelse_colored.png) 

#### Взглянем теперь во что преобразовывается код, в котором отсутствует ветка `else`
```kotlin
fun ifBody(x: Int): Int {
    var res = x

    if (x < 10) {
        res = x + 5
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
5: if_icmpge      12
8: iload_0
9: iconst_5
10: iadd
11: istore_1
12: getstatic     #12  // Field java/lang/System.out:Ljava/io/PrintStream;
15: iload_1
16: invokevirtual #18  // Method java/io/PrintStream.print:(I)V
19: iload_1
20: ireturn
```
Посмотрим теперь на control flow graph такого кода:

![if control flow graph](pics/ifs/ifbody_colored.png) 

#### Что из этого можно извлечь?
Для простого `if` паттерн следующий: 
-  начинается обязательно с `jump instruction` 
- `jump instruction` показывает на начало `else` или на конец всего `if`, т.е. границы тела `if` — от `jump instruiction` до `label`, на который он указывает
- если `else` есть, то внутри тела `if` обязательно есть `goto` с меткой, указывающей на конец блока `else`