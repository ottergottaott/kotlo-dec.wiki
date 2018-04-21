#### Пара наблюдений:
- `when`, работающий, как `switch` преобразуется в байткоде в `switch`

```kotlin
fun choice(x: Int): Int {
    when (x) {
        10 -> return 1
        5 -> return 2
        7 -> return 3
        8 -> return 4
        else -> return 5
    }
}
```

```jasmin
0: iload_0
1: tableswitch   { // 5 to 10
            5: 42
            6: 48
            7: 44
            8: 46
            9: 48
            10: 40
            default: 48
}
40: iconst_1
41: ireturn
42: iconst_2
43: ireturn
44: iconst_3
45: ireturn
46: iconst_4
47: ireturn
48: iconst_5
49: ireturn
```
- `when`, в котором условия сложнее обычного `switch`, превращается в кучу ифов

```kotlin
fun choice3(x: Int): Int {
    when(x) {
        in 10..20 -> return 2
        in 5..10 -> return 1
        in 0 .. 10 -> return 0
        else -> return 4
    }
}
```

```jasmin
0: iload_0
1: istore_1
2: bipush        20
4: bipush        10
6: iload_1
7: istore_2
8: iload_2
9: if_icmple     16
12: pop
13: goto          22
16: iload_2
17: if_icmplt     22
20: iconst_2
21: ireturn
22: bipush        10
24: iconst_5
25: iload_1
26: istore_2
27: iload_2
28: if_icmple     35
31: pop
32: goto          41
35: iload_2
36: if_icmplt     41
39: iconst_1
40: ireturn
41: bipush        10
43: iconst_0
44: iload_1
45: istore_2
46: iload_2
47: if_icmple     54
50: pop
51: goto          60
54: iload_2
55: if_icmplt     60
58: iconst_0
59: ireturn
60: iconst_4
61: ireturn
```

Важно, что внутри `when(x)` не может быть условий вида `< 10`, поэтому, если видим в байткоде `< 10`, то стоит поискать парное условие, потому что это соптимизированный `in range`

! Для `when {}` все аналогично, но там уже так нельзя, конечно, поэтому стоит подумать над этим побольше.


### Control flow graph
Исходник: 

```kotlin
fun whereX(x: Int): Int {
    var y: Int = 0

    when (x) {
        in 1..10 -> {
            y = x * 10
        }
        in 11..20 -> {
            y = x * 20
        }
        else -> {
            y = x * 30
        }
    }

    println(y + x)
    return y
}
```
Байт код

```jasmine
0: iconst_0
1: istore_1

2: iload_0
3: istore_2

4: bipush        10
6: iconst_1
7: iload_2
8: istore_3
9: iload_3
10: if_icmple     17

13: pop
14: goto          29

17: iload_3
18: if_icmplt     29

21: iload_0
22: bipush        10
24: imul
25: istore_1
26: goto          60

29: bipush        20
31: bipush        11
33: iload_2
34: istore_3
35: iload_3
36: if_icmple     43

39: pop
40: goto          55

43: iload_3
44: if_icmplt     55
47: iload_0
48: bipush        20
50: imul
51: istore_1
52: goto          60

55: iload_0
56: bipush        30
58: imul
59: istore_1

60: iload_1
61: iload_0
62: iadd
63: istore_2
64: getstatic     #12                 // Field java/lang/System.out:Ljava/io/PrintStream;
67: iload_2
68: invokevirtual #18                 // Method java/io/PrintStream.println:(I)V
71: iload_1
72: ireturn
```

Рисуночек

![Control flow graph](pics/when.png)