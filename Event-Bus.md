The JPower Event Module is written as a practical drop-in for the rather amazing Guava Event Bus. It has multiple different types of event buses including a network-based one that uses serialization to send events over the network.

The following event buses exist:
- Normal Event Bus (No Threading) (Default)
- Asynchronous Event Bus (Using Workers)
- Server Event Bus (Sends Events over the network)
- Client Event Bus (Receives Events from the network)

## Basics
The Event Bus works on a Publish-Subscribe (PubSub) system.

```java
import jpower.event.EventBus;
import jpower.event.EventHandler;

public class EventBusExample {
    /* Annotates the method as an event handler */
    @EventHandler
    public void handle(Event event) {
         System.out.println(event.data);
    }

    public static void main(String[] args) {
        /* Creates a new event bus */
        EventBus eventBus = new EventBus();
        /* Registers a new instance of this class as a event handler */
        eventBus.register(new EventBusExample());
        /* Create a new event */
        Event event = new Event();
        event.data = "Hello World!";
        /* Post the event, which should print 'Hello World!' to the console */
        eventBus.post(event);
    }

    static class Event {
         public String data;
    }
}
```