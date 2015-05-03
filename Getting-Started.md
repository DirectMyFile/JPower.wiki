# Gradle

```groovy
repositories {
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