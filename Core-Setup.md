### Dependencies

Kavas dependencies are hosted on [Maven Central](https://mvnrepository.com/search?q=io.github.merlinths), so make sure to include it as a repository.

```kotlin
repositories {
    mavenCentral()
}
```

Add the core dependency.

```kotlin
dependencies {
    implementation("io.github.merlinths:kava-core:1.0.0")   
}
```

### Context Receivers

Kava uses [Context Receivers](https://github.com/Kotlin/KEEP/blob/master/proposals/context-receivers.md),
a feature introduced in [Kotlin 1.6.20](https://kotlinlang.org/docs/whatsnew1620.html),
which is currently JVM-only. Since it's still experimental you
have to add ```-Xcontext-receivers``` as an additional compiler
argument.

For jvm **single-platform** projects.

```kotlin
tasks.withType<KotlinCompile> {
    kotlinOptions {
        freeCompilerArgs = listOf("-Xcontext-receivers")
    }
}
```

For a **multi-platform** projects.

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

<h1 align="center">Templates</h1>

There are two templates to get started a bit easier.
- [The Single-Platform JVM Template](https://github.com/MerlinTHS/SinglePlatformTemplate)
- [The Multi-Platform Template](https://github.com/MerlinTHS/MultiPlatformTemplate)