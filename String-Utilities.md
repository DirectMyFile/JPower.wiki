## Tokenizing
There is a custom tokenizer in JPower to make tokenizing by a character as simple as possible.
```java
List<String> out = StringUtils.tokenize("A|B|C|D|E|F", '|');
List<String> expected = ArrayUtils.toList(new String[] { "A", "B", "C", "D" , "E", "F"});
assert out.equals(expected);
```