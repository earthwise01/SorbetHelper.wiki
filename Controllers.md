# sorbet helper wiki - Controllers

### Table of Contents
* [Controllers](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#controllers)
---
* [Return Bubble Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#return-bubble-controller)
* [Light Cover Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#light-cover-controller)
* [Entity As Styleground Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#entity-as-styleground-controller)
* [Styleground As Entity Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#styleground-as-entity-controller)
* [Stylegrounds Above HUD Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#stylegrounds-above-hud-controller)
* [Winged Strawberry Direction Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#winged-strawberry-direction-controller)

> [!TIP]
> make sure to also check the tooltips in Lönn!!

# Controllers
Sorbet Helper contains a few various "controller" entities, which are typically invisible, uninteractable entities that have some sort of effect on the map, ranging from stuff like enabling visual effects to modifiying entity behavior.

Controllers may be either **per-room** or **global**.<br>
Per-room controllers will only have an effect in the room they are placed in, while global controllers will have an effect over the entire map.

Some controllers are **class name** controllers, which generally means that they have some sort of effect on entities with the specified C# class names.<br>
Class name controllers all have a few common variables, including:
* `Class Names` - A comma seperated list of C# entity class names the controller should affect.
* `Use Full Class Names` - Whether the controller should check for the fully qualified class names or just the name of the class
  (e.g, `Celeste.SummitCloud` vs `SummitCloud`).
* `Minimum Depth` - The minimum (closest to the camera) depth an entity can have while being affected by the controller. Allows restricting the controller to specific entities if you have multiple of the same type but with different depths.
* `Maximum Depth` - The maximum (farthest from the camera) depth an entity can have while being affected by the controller. Allows restricting the controller to specific entities if you have multiple of the same type but with different depths.
* `Global` - Whether the controller should be **global** or **per-room**. Per-room controllers process their entities at room load while global controllers apply automatically across the enitre map and process theirs on entity load instead.

## Return Bubble Controller
A **per-room** controller which modifies and has options for configuring the return bubble player state (`StCassetteFly`).

Fixes some unintended behavior if the state is cancelled prematurely and sets the flag `SorbetHelper_InReturnBubble` when in the bubble.

Has the following variables:
* `Time` - How long (in seconds) it should take the bubble to move to its destination.
* `Speed` - A speed the bubble should use to approximately determine its move time.
* `Use Speed` - Whether the bubble should move depending on the `Time` or `Speed` variable.
* `Easing` - The easer to use for the bubble's movement.
* `Collision Mode` - How the player should be able to collide with stuff while in the bubble.
  * `Vanilla` - The player collides with stuff the same as in a vanilla return bubble.
  * `SquishFix` - Same as `Vanilla`, but prevents the player from dying if they collide with a moving block while in the bubble.
  * `TriggersOnly` - Completely disables all collision while inside the bubble, with the exception of with triggers.<br>
    Fixes things like collecting berries inside solid tiles, exploding puffers, activating blocks like zip movers, etc.
  * `NoCollide` - Same as `TriggersOnly`, but also including triggers. Fully disables *all* collision.
* `Smooth Camera` - Whether the camera should smoothly follow the player in the bubble rather than perfectly snapping to them.
* `Refill Dash` - Whether the bubble should always refill the player's dash.

## Light Cover Controller
A **class name** controller which makes affected entities cover up any light touching them.

Has the following variables:
* `Alpha` - How strong the light cover is.
* See the above description of **class name** controllers.

Also available in [Decal Registry](https://github.com/EverestAPI/Resources/wiki/Decal-Registry) form as the `<sorbetHelper_lightCover/>` attribute.

## Entity As Styleground Controller
A **class name** controller which allows affected entities to be drawn as a styleground layer.

Will not work correctly just on its own, but rather requires the map to have an `Entity As Styleground Renderer` styleground with a matching tag field.

Has the following variables:
* `Tag` - The styleground tag used to match with an `Entity As Styleground Renderer` styleground.
* See the above description of **class name** controllers.

Also available in [Decal Registry](https://github.com/EverestAPI/Resources/wiki/Decal-Registry) form as the `<sorbetHelper_styleground rendererTag=""/>` attribute.<br>
This still has the same requirement of a matching Entity As Styleground Renderer (though note that a controller isn't required when using the decal registry attribute).

> [!TIP]
> expect to potentially broken behavior sometimes, especially if you're using this with an entity with particularly complex rendering-<br>
> this is likely not the fault of either me or whoever made the entity, but just a consequence of it (very reasonably) not expecting to be in these conditions, sorry!

## Styleground As Entity Controller
A **global** controller which draws stylegrounds with a matching tag field as entities at the specified depth.

Has the following variables:
* `Tag` - The styleground tag to affect.
* `Depth` - The visual depth the stylegrounds should be drawn at. Higher values mean farther behind in the scene.

Could maybe be considered a sort of "Styleground Depth Controller", the name is mostly for technical accuracy and consistency with the Entity As Styleground Controller.

## Stylegrounds Above HUD Controller
A **global** controller which makes stylegrounds with the `sorbetHelper_drawAboveHud` tag draw above the HUD.

Has the following variable:
* `Pause Behavior` - How pausing should affect the stylegrounds.
  * `Disable When Paused` - The stylegrounds will pause, and appear behind the pause menu.
  * `Update When Paused` - The stylegrounds will appear above the pause menu and continue updating.
  * `Pause Above` - The stylegrounds will pause, but still appear above the pause menu.

The Lönn plugin also contains a rough tutorial on setting the controller up, with a few more miscellaneous details included.

> [!NOTE]
> somewhat unintuitively, stylegrounds above the hud cannot be affected by any colorgrades, due to the fact that the hud itself is not affected by colorgrades either.

## Winged Strawberry Direction Controller
A **per-room** controller which allows changing the direction winged strawberries fly.