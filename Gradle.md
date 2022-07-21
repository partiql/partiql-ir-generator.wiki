## PIG Gradle Plugin

```groovy
plugins {
    id 'pig-gradle-plugin'
}
```

### Source Sets
```groovy
sourceSets {
    main {
        pig {
            // in addition to the default 'src/main/pig'
            srcDir 'path/to/type/universes'
        }
    }
    test {
        pig {
            // in addition to the default 'src/test/pig'
            srcDir 'path/to/test/type/universes'
        }
    }
}
```

### Configuration
```
pig {
  target = "kotlin" // required
  namespace = ... // optional
  template = ... // optional
  outDir = 'build/generated-sources/pig/' // default
}
```

### Tasks

| Task Name                 | Depends On                    |
|---------------------------|-------------------------------|
| compileJava               | generatePigSource             |
| compileTestJava           | generatePigTestSource         |
| compile*SourceSet*Java    | generatePig*SourceSet*Source  |

---

## Using PIG without Gradle

Without the aforementioned plugin, the best way to use pig with gradle is:

- Add a dependency on PIG in your project's `buildSrc/build.gradle` file. This will make the API of PIG available to all
  other `build.gradle` files in your project.
  ([Example](https://github.com/partiql/partiql-lang-kotlin/blob/main/buildSrc/build.gradle#L9))
- Add a dependency on PIG's runtime library in your project.
  ([Example](https://github.com/partiql/partiql-lang-kotlin/blob/28701e23cf3bd397a67e8d9ab4f68feff953aea1/lang/build.gradle#L48))
- Add a custom task that uses PIG's internal
  APIs. ([Example](https://github.com/partiql/partiql-lang-kotlin/blob/51e7da7b5e63e45f01c4df101168b2117a17a2d1/lang/build.gradle#L64-L96))
- Make sure your custom task executes *before* the `compileKotlin` task.
  ([Example](https://github.com/partiql/partiql-lang-kotlin/blob/28701e23cf3bd397a67e8d9ab4f68feff953aea1/lang/build.gradle#L89))

