The main function first initialises the game objects and stores them as `std::shared_ptr<>`s. It also registers them to the `GameRender` class via `GameRender::getInstance().registerDrawable()`. Then we enter the game loop, where we first poll all input events. If the window has been closed, the main function will end after cleaning up resources (specifically `EmptyTextures` through `EmptyTextures::getInstance().cleanup();`, more on this below). Otherwise, key presses and releases are stored in the `InputManager` utility class. Then the window is cleared, and we start processing the game. 

First, we execute `PRE_INPUT` events. This means the events that were emitted to the `EventBus` class with execution time marked as `PRE_INPUT` are passed onto their listeners. Afterwards, we handle player input. This method call will handle player movement and any ability usage. Then we execute `PRE_PHYSICS` events after which we handle physics through the `CollisionsHandler` class. This class also sends all contacts to the ContactsHandler, which determines states like whether the player is grounded. Then we execute `POST_PHYSICS` events and execute all callbacks that have been scheduled to the `Scheduler`. Then we render all the game objects. At the end we also draw hitboxes to the window for debugging and some other helpful information such as the FPS, player's velocity and position.

The following diagram summarises the flow described above:

```mermaid
flowchart TD
    A[Main Function] --> B[Init Game Objects]
    B --> C[Register in GameRenderer]

    C --> D[Game Loop]
    D --> E[Poll Input → InputManager]
    E --> F[Execute PRE_INPUT Events]
    F --> G["PlayerInputHandler.update(dt)"]
    G --> H[Execute PRE_PHYSICS Events]
    H --> I["Physics: CollisionsHandler.update(dt)"]
    I --> J[Execute POST_PHYSICS Events]
    J --> K["Scheduler.update(dt)"]
    K --> L["GameRenderer.render(window, dt)"]
    L --> M[Debug Print & Hitboxes]
    M --> D
```

When the window is closed, we call `EmptyTextures::getInstance().cleanup()` before returning. This is because any `sf::Texture` objects must be destroyed before the `window` object (defined in the beginning of `main.cpp`) is destroyed. It is a SFML quirk that was a bug in the project for a long time. `EmptyTextures` is a singleton and so, as a global variable, it is destroyed after everything in the main function is. Hence we need it to be cleaned up explicitly but not the other `sf::Texture` owning objects as they are all scoped in `main.cpp`, destroyed before the `window` object is, as long as they are defined after the `window` object.