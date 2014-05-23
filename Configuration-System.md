JPower contains a very powerful configuration system with a subset of YAML.

### Format
Comments are allowed in Bash Style.

The Config can be parsed with a YAML Parser for compatibility.

```yaml
# Comment
key: value
```

The following is not yet supported:
- Arrays
- Nested Maps

The Config Format is a strict single map of a key to a value.
```yaml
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
```yaml
# A Basic Test Property
test: Testing
```