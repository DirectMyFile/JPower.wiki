A worker is a thread that has a queue of tasks to execute. Tasks can be added, canceled, or removed.

## Basic Usage
```java
import jpower.core.Worker;
import jpower.core.Task;

public class WorkerExample {
    public static void main(String[] args) {
        /* Creates a new worker */
        Worker worker = new Worker();
        /* Starts the worker in a new thread */
        worker.start();
        /* Create a task from a lambda */
        Task task = () -> {
            System.out.println("Hello from a worker!");
            System.out.println("The current thread is " + Thread.currentThread().getName());
        };
        /* Add a task to the worker's task queue */
        worker.addTask(task);
        /* Blocks the current thread until the task queue is empty */
        worker.waitFor();
        /* Stops the Worker */
        worker.stop();
    }
}
```