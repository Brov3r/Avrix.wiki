# Using events

Avrix has its own event subscription system. All default and custom events are available to you, and you can subscribe to each of them. However, for this you must fulfill several conditions.

## Creating a class

All event handlers must implement the corresponding abstract event classes from the [`events`](https://brov3r.github.io/Avrix/com/avrix/events/package-summary.html) package in Avrix:

```java
/**
 * Handles the event when the server initializes.
 * Extends {@link OnServerInitializeEvent} to override handling method.
 */
public class OnServerInitializeHandler extends OnServerInitializeEvent {
    /**
     * Handles the event when the server initializes by initiating inventory updates.
     */
    @Override
    public void handleEvent() {
        // Code...
    }
}
```

In the documentation you can find a complete description of the event and the available arguments in `handleEvent`.
There are events that overload `handleEvent` with different arguments, so you need to be clear about what exactly you want to achieve.

After creating the `OnServerInitializeHandler` class (for example), it needs to be registered as a listener at the entry point:

```java
/**
 * Main entry point of the example plugin
 */
public class Main extends Plugin {
    /**
     * Code
     */

    /**
     * Constructs a new {@link Plugin} with the specified metadata.
     * Metadata is transferred when the plugin is loaded into the game context.
     *
     * @param metadata The {@link Metadata} associated with this plugin.
     */
    public Main(Metadata metadata) {
        super(metadata);
    }

    /**
     * Called when the plugin is initialized.
     * <p>
     * Implementing classes should override this method to provide the initialization logic.
     */
    @Override
    public void onInitialize() {
        EventManager.addListener(new OnServerInitializeHandler());
        // With Priority
        // EventManager.addListener(new OnServerInitializeHandler(), Priority.HIGHEST);
    }

    /**
     * Code
     */
}
```

In addition to the handler object, you can optionally specify the execution priority. The higher the priority, the earlier the event will be executed in relation to other handlers with lower priority. Without specifying a priority it will be set to `NORMAL`