JPower contains a very powerful configuration system with a custom syntax.

### Basics
```java
Configuration config = new Configuration();
config.set("test", "Testing");
assert config.get("test").equals("Testing");
```