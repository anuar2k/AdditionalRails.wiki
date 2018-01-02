AdditionalRails provides a system, which sends events to carts passing over an [[Activator Rail]]. You can use it to implement your own cart, which can be activated by it.

To make your cart listen for the event, create a system and add handlers for `CartActivatedEvent` and `CartDeactivatedEvent` events.

```java
@ReceiveEvent(components = {YourNewCartComponent.class})
public void cartActivatedEvent(CartActivatedEvent event, EntityRef entity) {
  //handle the event here
}
```
The same goes for `CartDeactivatedEvent`.

Don't forget to make your new cart have a component differentiating it from other carts.

You can take a look at `ExampleActivableCartAction.java` and `ExampleActivableCartComponent.java` - these are the examples on how to use [[Activator Rail]] system.