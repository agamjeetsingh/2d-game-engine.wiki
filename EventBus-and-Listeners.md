The EventBus provides a thread-safe communication mechanism between different systems (e.g., Input, Physics, Scheduler). Instead of direct calls, events are emitted and dispatched to listeners at defined execution times.

## Features

### Accessing the EventBus

The `EventBus` class is currently a singleton and can be accessed via `EventBus::getInstance()`.

### Event Emission

Events can be emitted through the `void emit(T event, EventExecuteTime execute_time)` method. It accepts any class as the first parameter and the time-to-execute the event from the `EventExecuteTime` enums. When you emit an event, it is wrapped into a type-erased `Event` object. Internally, the type is tracked via std::type_index, allowing the bus to dispatch to listeners of the correct type without needing to know the event’s concrete class at compile time. If no listener is currently registered for the event’s type, the event is discarded. Otherwise, the event is queued up to be dispatched to the listeners at the given execution time (more on this below). This is with the exception of the `EventExecuteTime` being `NOW` in which case its passed onto the listeners immediately.

### Event Execution

Events are executed in FIFO order per execution time. For each event, the listeners are called according to their `ListenerPriority` in this order: `LOWEST` -> `LOW` -> `NORMAL` -> `HIGH` -> `HIGHEST` -> `MONITOR`. If multiple listeners have the same priority, then their relative order is NOT necessarily the order they were registered in.

### Listener

The `Listener` class stores the type information about the event it listens to through `std::type_index`. It also stores its `ListenerPriority`. It keeps the callback in a type-erased field of type `std::function<void(const void*)>`. Since the Listener’s constructor requires the type index explicitly, you have to construct listeners via the helper Listener::make_listener<T> (the Listener's constructor is private). It takes in a call-back and a `ListenerPriority` (which defaults to `ListenerPriority::NORMAL`). The call-back *must* satisfy the constraint that it takes in a `const T&` and returns `void` where T is the template parameter (the event type).

### Listener Registration

Listeners are registered upon construction (from the listener's constructor) through the `EventBus` method `void registerListener(Listener listener)`.

### Example Usage

```
// Inside ContactsHandler::emitPlayerEvents()
for (const auto& object: std::views::keys(contacts)) {
    if (object.get().isPlayer() && !onLand(object.get(), true) && onLand(object.get())) {
        auto contacts = restingOnSurfaces(object.get());
        assert(!contacts.empty());
        EventBus::getInstance().emit(PlayerLanded{*object.get().isPlayer(), contacts[0]}, EventExecuteTime::POST_PHYSICS);
    }
}
```

```
// Inside Player's constructor
Listener::make_listener<PlayerLanded>([this](const PlayerLanded& event) {
    if (event.player != *this) return; // Ignore if it is a different player
    SoundManager::getInstance().play(SoundEffect::LAND);
    if (getTotalVelocity().y >= MAX_FALL) {
        squeeze({1.2, 0.8}, 0.05, 0.1);
    }
}, ListenerPriority::HIGH)
```

### Thread Safety
It is okay for a listener to call `registerListener()` or `emit()` but it must not call the `clear()` method. The `clear()` method is not thread-safe and can only be called when no other thread is touching the EventBus. A listener can call the `execute()` method as well but it must NOT call the execution of the events with the same `EventExecuteTime` as the one being executed right now. Apart from these caveats about what a listener can call, and the `clear()` method, the class EventBus is fully thread-safe.

### Gotchas

The correctness of the system depends on calling `EventBus::execute(EventExecuteTime)` at the right times in your main loop (e.g. `POST_PHYSICS`, `PRE_INPUT)`.