Kava provides a delegation for every optional datatype [currently supported](https://github.com/MerlinTHS/Kava/wiki/Supported-Types).
Each of the them either returns a valid instance of its type or fails, which results in the end of the surrounding ```ValidationScope```.
Because they're in the same package, you don't need to import them separately.

```kotlin
import io.mths.kava.validator.extensions.getValue
import java.util.Optional

data class Person(
    val name: String,
    val age: Int
)

fun main() = kava {
    val person by getPerson()
    
    println("${person.name} is ${person.age} years old!")
}

fun getPerson(): Optional<Person> =
    optional {
        Person(name = "Peter", age = 42)
    }
```

You can add your own validated delegations by creating a custom validator and annotate it with ```@GenerateExtensions```.
See [Custom Types]().