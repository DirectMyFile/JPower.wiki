JPower tries to include as many tests as possible to help ensure stability.

## Analyzing Tests
Tests can be analyzed using the [Jenkins Test Results](https://kaendfinger.ci.cloudbees.com/job/JPower/lastCompletedBuild/testReport/jpower.core.test/) page.

## Writing Tests
Tests are written with JUnit. All tests are located in a package format of 'jpower.{moduleNameLowercase}.test'

### Basic Test
```java
package jpower.core.test;

import jpower.core.MultiMap;
import org.junit.Before;
import org.junit.Test;

import static org.junit.Assert.*;

public class MultiMapTest
{
   private MultiMap<String, String> multiMap;

   @Before
   public void prepare()
   {
      multiMap = new MultiMap<>();
   }

   @Test
   public void testBasics()
   {
      multiMap.add("Tests", "Test1");
      multiMap.add("Tests", "Test2");
      assertEquals(2, multiMap.getAll("Tests").size());
      assertTrue(multiMap.contains("Tests", "Test1"));
      assertTrue(multiMap.contains("Tests", "Test2"));
      assertFalse(multiMap.isEmpty());
      assertFalse(multiMap.isEmpty("Tests"));
   }
}
```

This test contains many assertions to ensure stability of the class that is being tested.

### Advanced Test
```java
package jpower.core.test;

import jpower.core.utils.ArrayUtils;
import jpower.core.utils.StringUtils;
import org.junit.Test;

import java.util.stream.Stream;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;

public class RandomTest
{
   @Test
   public void testStringRandomness()
   {
      int times = 50;
      int count = 0;
      while (count < times)
      {
         String[] strings = StringUtils.random(50, 20);
         Stream.of(strings).forEach(System.out::println);
         assertFalse(ArrayUtils.containsDuplicates(strings));
         count++;
      }
   }

   @Test
   public void testStringLength()
   {
      String random = StringUtils.random(50);
      assertEquals(50, random.length());
   }
}
```
