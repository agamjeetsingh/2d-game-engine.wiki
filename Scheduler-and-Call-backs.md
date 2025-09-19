The Scheduler is a thread-safe class through which you can schedule (possibly repeating) callbacks. For example, it enables you to run a lambda function every frame (or every t seconds) and then stop it whenever you want. You can run delayed callbacks and single-time callbacks. All the callbacks are cancellable/stoppable always, if they haven't been stopped yet.

## Features

### Accessing the Scheduler

The `Scheduler` class is currently a singleton and can be accessed via `Scheduler::getInstance()`.

### Scheduling an event

The `Scheduler` class has a `schedule` class to which you can pass the parameters of the constructor of a `ScheduledEvent`. The method will allocate a `ScheduledEvent` on the heap with `std::make_shared`, register it to be executed by the scheduler, and return the shared pointer to it.

### Running the scheduler

The `Scheduler` is updated with time `dt` using the `update()` method.

### Cancelling all events

There is a method called `cancelAllEvents()` which cancells all events. It is meant to be used mostly for debugging purposes.

### Thread Safety

All methods are thread-safe. Events themselves can schedule events but they shouldn't call the `update()` or `cancellAllEvents()` method as that will lead to a dead-lock.

### Example Usage

```
void SoundLoop::start() {
    begin_sound = SoundManager::getInstance().play(loop_begin);
    if (start_loop_event) start_loop_event->cancel();
    start_loop_event = Scheduler::getInstance().schedule([this](std::shared_ptr<ScheduledEvent> event, float dt) {
        if (loop_sound) loop_sound->stop();
        loop_sound = SoundManager::getInstance().play(loop, true);
    }, SoundManager::getInstance().getDuration(loop_begin));
}
```

```
// Uses both event pointer and deltaTime
auto dash_snapshot_func = [this, alpha = static_cast<float>(255)](std::shared_ptr<ScheduledEvent> event, float deltaTime) mutable {
        snapshot_first->setAlpha(static_cast<uint8_t>(alpha));
        if (alpha == 255.0) {
            snapshot_first->update();
        }

        GameRender::getInstance().draw(snapshot_first, -1);

        alpha *= std::exp(-5 * deltaTime);
        if (alpha <= 1) {
            event->cancel();
        }
    };

    dash_snapshot = Scheduler::getInstance().schedule(std::move(dash_snapshot_func), Player::DASH_FIRST_SNAPSHOT_TIME, true, 0);
```