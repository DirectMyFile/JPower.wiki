## Java Style

- Indention: 3 Spaces
- Braces: On new line

Example:
```java
public class Test
{
   public static void main(String[] args)
   {
   	if (args.length != 1)
   	{
   		System.out.println("Usage: Test <Input>");
   	}
   	else
   	{
   		String input = args[0];
   		System.out.println("Input is: " + input);
   	}
   }
}
```