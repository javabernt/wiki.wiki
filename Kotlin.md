# Fillesing

```kotlin
val file = File(ClassLoader.getSystemResource("basic/numbers.txt").file)
val file = File("resources/basic/numbers.txt")

kotlin file.forEachLine { print("$it ") }
```