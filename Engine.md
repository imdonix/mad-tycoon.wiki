# Game loop
![to](uploads/1e05570c126079dfa60424e24b02e46c/to.png)

## Destroy
Here the objects get removed from the game witch was marked by `World.destroy(obj)` in the last update.\
(We cant remove immediately coz its locked by the iterator)
## Update
The main loop where the business logic happens. You can found this in `World`, `GameObject`. `Task`, by the `update(float dt)`

### What is `deltaTime` (aka dt)
The delta time describes how much time left since the last update in `seconds`.\
Which mean if you want to create a "timer" you have to do something like this:
```java
void update(float dt)
{
   time+=dt;
}
```
This will make the loop not dependent to the frame rate. For example:
```
In 5 fps: time = 0.2 + 0.2 + 0.2 + 0.2 + 0.2 = 1
In 4 fps: time = 0.25 + 0.25 + 0.25 0.25 = 1
```
## Render
Here the `GameObject`s get rendered to the canvas, this based on the `getPosition` and `getLayer`

## GUI
Here the `World` state get's draw to the HUD bar.

# Tasks