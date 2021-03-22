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

- You can control entities by assigning tasks. 
- The entity always looking for a task new task if it does't have one via `Entity.getNewTask`. 
- The task is done after the `Task.interact` happen.
- The task can be over set before the previous is done by `Entity.setTask`

A Task has 2 state witch are `doing` and `interact`, the doing is abstracted into 2 types:

## `WaitTask`

Here the entity has to wait for `x` sec before it can do the interaction.

## `GoTask`

Here the entity has to reach the position before it can do the interaction.

## Example

```java
public class BuyFood extends GoTask<Visitor, Restaurant>
{
    public Play(Visitor entity, Restaurant target) {
        super(entity, target);
    }

    @Override
    protected void start()
    {
       //You don't have set the WALK animation coz the GoTask will.
    }

    @Override
    protected void interact()
    {
        try {
            target.buyFood(entity);
            entity.setTask(new Eat(entity));
        } catch (NoCoverageException e)
        {
            System.out.println(String.format("%s has no money for food", entity));
            entity.setTask(new LeavePark(entity));
        }
    }
}
```


```java
public class Eat extends WaitTask
{
    public static final float EAT_TIME = 3F;
    public static final float FOOD_AMOUNT = 0.5F;


    public Idle(Entity entity) {
        this(entity, EAT_TIME);
    }

    @Override
    protected void start()
    {
        entity.getSprite().setState(AnimatedSprite.EAT);
    }

    @Override
    protected void interact()
    {
        entity.addFood(FOOD_AMOUNT);
    }
}
```
