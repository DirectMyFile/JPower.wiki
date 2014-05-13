JPower contains a very powerful configuration system with a custom syntax.

### Basics
```java
Configuration config = new Configuration();
Property prop = config.getProperty("test");
prop.addComment("A Basic Test Property");
prop.set("Testing");
assert config.get("test").equals("Testing");
config.save(new File("test.cfg"));
```
`test.cfg` output
```coffeescript
# A Basic Test Property
test: Testing
```