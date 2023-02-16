<h1 align="center">Core</h1>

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

<h1 align="center">Annotation Processor</h1>


To use the annotations and the corresponding processor to generate
extensions
- Apply the [KSP Compiler - Plugin](https://kotlinlang.org/docs/ksp-overview.html)
- Include the _annotations_ - dependency.
- Add the generated directory to your source sets.

For jvm **single-platform** projects.

```kotlin
plugins {
    id("com.google.devtools.ksp") version "1.8.0-1.0.8"
}

implementation {
    implementation("io.github.merlinths:kava-annotations:1.0.3")
    
    add("ksp", "io.github.merlinths:kava-processor:1.0.0")
    add("kspTest", "io.github.merlinths:kava-processor:1.0.0")
}

kotlin {
    sourceSets {
        main {
            kotlin.srcDir("build/generated/ksp/main/kotlin")
        }

        test {
            kotlin.srcDir("build/generated/ksp/test/kotlin")
        }
    }
}
```

For a **multi-platform** projects.

```kotlin
plugins {
  id("com.google.devtools.ksp") version "1.8.0-1.0.8"
}

kotlin {
    jvm {
        compilations.all {
            kotlinOptions {
                freeCompilerArgs = listOf("-Xcontext-receivers")
            }
        }
    }

    sourceSets {
        val jvmMain by getting {
            dependencies {
                implementation("io.github.merlinths:kava-core:1.0.0")
                implementation("io.github.merlinths:kava-annotations:1.0.3")
            }

            kotlin.srcDir("build/generated/ksp/jvm/jvmMain")
        }
        val jvmTest by getting {
            dependencies {
                implementation("io.github.merlinths:kava-core:1.0.0")
                implementation("io.github.merlinths:kava-annotations:1.0.3")
            }

            kotlin.srcDir("build/generated/ksp/jvm/jvmTest")
        }
    }
}

dependencies {
    add("kspJvm", "io.github.merlinths:kava-processor:1.0.0")
    add("kspJvmTest", "io.github.merlinths:kava-processor:1.0.0")
}
```

<h1 align="center">Templates</h1>

There are two templates to get started a bit easier.
- [The Single-Platform JVM Template](https://github.com/MerlinTHS/SinglePlatformTemplate)
- [The Multi-Platform Template](https://github.com/MerlinTHS/MultiPlatformTemplate)