Macchiato is an enhanced compiler-plugin assisted Kava flavor (currently in development).
It will be much easier to use 3d-party libraries with Macchiato than it's now with Vanilla.

```kotlin
// 3d-party functions
fun getGreetingFromJava(): String? =
  "Hey"

fun getNameFromFramework(): Optional<String> =
  Optional.of("Macchiato")
```

Optional types will be automatically unwrapped by the plugin.
You no longer have to annotate your functions.

```kotlin
fun main() = kava {
  val greeting = getGreetingFromJava()
  val name = getNameFromFramework()

  println("$greeting $name!")
}
```