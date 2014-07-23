JPower contains a very powerful configuration system.

## File Format
Comments are allowed in Bash Style.

```
# Comment
key=value
```

The Config Format is a strict single map of a key to a value.

## Basics
```java
Configuration config = new Configuration();
Property prop = config.getProperty("test");
prop.addComment("A Basic Test Property");
prop.set("Testing");
assert config.get("test").equals("Testing");
config.save(new File("test.cfg"));
```
`test.cfg` output
```yaml
# A Basic Test Property
test=Testing
```