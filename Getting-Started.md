## Building with JPower
### Gradle

```groovy
repositories {
    // We use some dependencies from Maven Central.
    mavenCentral()
    // We host our own Maven repository.
    maven {
        name = "directcode"
        url = "http://nexus.directcode.org/nexus/content/repositories/releases/"
    }
}

dependencies {
    // Pick and choose what libraries you need,
    // they all have inter-dependencies, so if
    // one needs another, it will retrieve it
    // automatically.
    compile "org.directcode.jpower:Core:1.0.0"
    compile "org.directcode.jpower:Event:1.0.0"
    compile "org.directcode.jpower:IRC:1.0.0"
    compile "org.directcode.jpower:Socket:1.0.0"
}
```

## Examples
See our [[Examples]] page