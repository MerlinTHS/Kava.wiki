_Vanilla_ is the first compiler-plugin assisted flavor of _Kava_.

Functions annoated with ```@Kava``` will be transformed by the plugin, to run inside a ```ValidationContext```. That's why you can use all the _Kava_ stuff inside, without wrapping it into a scope builder like ```optional```.

```kotlin
@Kava
fun parseName(greeting: Name): String {
  + greeting { isNotBlank() and ensWith("!") }

  val name by "Hello\\s([^!]*)!"
        .toRegex()
        .find(greeting)

  return name.groupValues[1]
}
```

When calling it from inside a ```ValidationContext``` validation is done automatically.
There's no need to use [Validation by Delegation]() or the [Snowflake Extension]().

```kotlin
fun main() = kava {
  val name = parseName("Hello Vanilla!")

  println("Bye $name!")
}
```

To call it from outside a ```ValidationContext```, wrap it into the scope builder of the type you're interested in.
For example a ```java.util.Optional```.

```kotlin
fun main() {
  val mayName = optional {
    parseName("Hello Vanilla!")
  }

  mayName.ifPresent { name ->
    println("Bye $name!")
  }
}
```

Or as a nullable type.


```kotlin
fun main() {
  val mayName = nullable {
    parseName("Hello Vanilla!")
  }

  if (mayName != null) {
    println("Bye $mayName!")
  }
}
```

**So the call-site decides which optional type should be used to represent the value!**