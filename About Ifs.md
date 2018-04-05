### Во что преобразовываются конструкции вида `b?.length?:-1`

Для вот такой функции:

```kotlin
fun ifNull2(b: String?): Int {
    return b?.length ?: -1
}
```