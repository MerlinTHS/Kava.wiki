## Installation

Make sure Maven Central is set as a repository.

```kotlin
repositories {
    mavenCentral()
}
```

Add the core dependency. Refer to [MavenRepository](https://mvnrepository.com/search?q=io.github.merlinths) for the latest versions.

```kotlin
dependencies {
    implementation("io.github.merlinths:kava-core:1.0.0")   
}
```

Kava uses [Context Receivers](https://github.com/Kotlin/KEEP/blob/master/proposals/context-receivers.md),
a feature introduced in [Kotlin 1.6.20](https://kotlinlang.org/docs/whatsnew1620.html),
which is currently JVM-only. Since it's still experimental you
have to add ```-Xcontext-receivers``` as an additional compiler
argument.

For single-platform (JVM) projects.

```kotlin
tasks.withType<KotlinCompile> {
    kotlinOptions {
        freeCompilerArgs = listOf("-Xcontext-receivers")
    }
}
```

For a multi-platform projects.

```kotlin
kotlin {
    jvm {
        compilations.all {
            kotlinOptions {
                freeCompilerArgs = listOf("-Xcontext-receivers")
            }
        }
    }
}
```

There are two templates to get started a bit faster.
One for [single-platform JVM]()
and one for [multi-platform]() projects.

## Hello World!

*Kava* comes with a few top-level functions which provide
a scope for validation.
- ```nullable<Type>``` Returns ```Type``` or ```null```
- ```optional<Type>``` Returns ```Type``` wrapped into ```java.util.Optional```
- ```validate``` Returns a ```ValidationResult``` ( ```Success``` or ```Failure``` )
- ```kava``` Returns always ```Unit```

```kava``` can be used to execute code only in case the preceding code succeeds, without caring about the overall result of the scope, whereas ```validate``` offers a convenient way to handle failure or success with the extension functions ```onSuccess``` or```onFailure```.

```kotlin
import com.github.merlinths.io.validator.*

fun main() {
    validate {
        val name by getName()

        println("Hello $name!")
    } onSuccess {
        println("Success is all around us!")
    } onFailure {
        println("Operation failed!")
    }
}

fun getName(): String? =
    nullable { "Kava" }
```

The code inside ```validate``` runs in the context of a ```ValidationScope```.
This scope allows you to use **delegated validations**. Each of the validations
either returns a validated instance of its type or fails, which results
in the end of the ```ValidationScope```. In the example above, the scope
would have been left, if ```getName``` had returned ```null```. 
<br />
>To achieve this stop of execution, a ```ValidationException``` is thrown.
So be careful when catching exceptions inside a ```ValidationScope```.
