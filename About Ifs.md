### Немного про if not null
#### Во что преобразовываются конструкции вида `b?.length?:-1`
```kotlin
fun ifNull2(b: String?): Int {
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

#### Во что преобразовывается обычный `if (b != null)`
```kotlin

fun ifNull3(b: String?): Int {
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

Код, очевидно, делает одно и тоже, но в первом случае появляется `dup` и `pop`, что в общем-то логично: 
- `dup` дублирует top стека
- над первым значением мы выполним `ifnull`
- у второго либо `invokevirtual`, либо просто выкинем его с помощью `pop`


