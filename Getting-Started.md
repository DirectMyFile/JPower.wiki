## Gradle
add the following to your `build.gradle` file.

```groovy
repositories {
    maven {
        url "https://oss.sonatype.org/content/repositories/snapshots/"
    }
}

dependencies {
    compile "com.directmyfile.jpower:jpower-core:1.3.2-SNAPSHOT"
}
```

To use another module, add the line with {module} replaced with the name of the module in all lowercase to the dependencies block.

```groovy
compile "com.directmyfile.jpower:jpower-{module}:1.3.2-SNAPSHOT"
```