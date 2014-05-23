The Factory pattern is quite common. JPower's definition of a Factory is a class that when configured produces different objects that have the same configuration. JPower `Factory` interface is defined as:

### Factory Interface
```java
package jpower.core;

public interface Factory<T>
{
    T create();
}
```

### Example Implementation
```java
package jpower.core;

public class TaskFactory implements Factory<Task>
{
   private final Task original;

   public TaskFactory(Task original)
   {
      this.original = original;
   }

   @Override
   public Task create()
   {
      /* Equivalent to: return () -> original.execute(); */
      return original::execute;
   }
}
```

### Recommendations
- The object should work exactly the same as another object from the same factory.
Example (Should Compile and Execute Correctly):
```java
Wrapper<Integer> i = Wrapper.of(0);
Factory factoryA = new TaskFactory(() -> i.set(i.get() + 1));
Factory factoryB = new TaskFactory(() -> i.set(i.get() + 1));
assert factoryA.create() != factoryB.create();
factoryA.create().execute();
factoryA.create().execute();
factoryB.create().execute();
factoryB.create().execute();
assert i.get() == 4;
```