# sorbet helper wiki - Controllers
(finished)

### Table of Contents
* [Controllers](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#controllers)
---
* [Return Bubble Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#return-bubble-controller)
* [Light Cover Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#light-cover-controller)
* [Entity As Styleground Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#entity-as-styleground-controller)
* [Styleground As Entity Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#styleground-as-entity-controller)
* [Stylegrounds Above HUD Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#stylegrounds-above-hud-controller)
* [Winged Strawberry Direction Controller](https://github.com/earthwise01/SorbetHelper/wiki/Controllers#winged-strawberry-direction-controller)

<br>

> [!TIP]
> make sure to also check the tooltips in Lönn!!

# Controllers
Sorbet Helper contains a few various "controller" entities, which are typically invisible uncollidable entities that have some sort of effect like enabling visual effects or modifying game behavior or whatever.

controllers may be either **per-room** or **global**.<br>
per-room controllers will only have an effect in the room they are placed in, while global controllers will have an effect over the entire map.

some controllers are **class name** controllers, which generally means that they have some sort of effect on entities with the specified C# class names.<br>
class name controllers all have a few common variables, including:
* `Class Names` - a comma separated list of C# entity class names the controller should affect.
* `Use Full Class Names` - whether the controller should check for the fully qualified class names or just the name of the class
  (e.g, `Celeste.SummitCloud` vs `SummitCloud`).
* `Minimum Depth` - the minimum (closest to the camera) depth an entity can have while being affected by the controller. allows restricting the controller to specific entities if you have multiple of the same type but with different depths.
* `Maximum Depth` - the maximum (farthest from the camera) depth an entity can have while being affected by the controller. allows restricting the controller to specific entities if you have multiple of the same type but with different depths.
* `Global` - whether the controller should be **global** or **per-room**. per-room controllers process their entities at room load while global controllers apply automatically across the enitre map and process theirs on entity load instead.

## Return Bubble Controller
a **per-room** controller which modifies and has options for configuring the return bubble player state (`StCassetteFly`).

fixes some unintended behavior if the state is cancelled prematurely and sets the flag `SorbetHelper_InReturnBubble` when in the bubble.

has the following variables:
* `Time` - how long (in seconds) it should take the bubble to move to its destination.
* `Speed` - a speed the bubble should use to approximately determine its move time.
* `Use Speed` - whether the bubble should move depending on the `Time` or `Speed` variable.
* `Easing` - the easer to use for the bubble's movement.
* `Collision Mode` - how the player should be able to collide with stuff while in the bubble.
  * `Vanilla` - the player collides with stuff the same as in a vanilla return bubble.
  * `SquishFix` - same as `Vanilla`, but prevents the player from dying if they collide with a moving block while in the bubble.
  * `TriggersOnly` - completely disables all collision while inside the bubble, with the exception of with triggers.<br>
    fixes things like collecting berries inside solid tiles, exploding puffers, activating blocks like zip movers, etc.
  * `NoCollide` - same as `TriggersOnly`, but also including triggers. Fully disables *all* collision.
* `Smooth Camera` - whether the camera should smoothly follow the player in the bubble rather than perfectly snapping to them.
* `Refill Dash` - whether the bubble should always refill the Madeline's dash.

## Light Cover Controller
a **class name** controller which makes affected entities cover up any light touching them.

has the following additional variable:
* `Alpha` - how strong the light cover is.

also available in [Decal Registry](https://github.com/earthwise01/SorbetHelper/wiki/Decal-Registry#sorbethelper_lightcover) form as the `<sorbetHelper_lightCover/>` attribute.

## Entity As Styleground Controller
a **class name** controller which allows affected entities to be drawn as a styleground layer.

will not work correctly just on its own, but rather requires the map to have an *[Entity As Styleground Renderer](https://github.com/earthwise01/SorbetHelper/wiki/Styleground-Effects#entity-as-styleground-renderer)* styleground with a matching tag field.

has the following additional variable:
* `Tag` - The styleground tag used to match with an *Entity As Styleground Renderer* styleground.

also available in [Decal Registry](https://github.com/earthwise01/SorbetHelper/wiki/Decal-Registry#sorbethelper_styleground) form as the `<sorbetHelper_styleground rendererTag=""/>` attribute.<br>
this still has the same requirement of a matching *Entity As Styleground Renderer* (though note that a controller isn't required when using the decal registry attribute).

could be nice for making already kinda "styleground-like entities" (clouds, waterfalls, etc) actually look like and be one. can be particularly neat in high darkness/bloom contexts to help them blend in more, or just to be able to layer them between actual stylegrounds.

> [!NOTE]
> be prepared to very occasionally find that some entities don't work correctly, especially if they have particularly complex rendering-<br>
> this is likely not the fault of either me or whoever made the entity, but just a consequence of it (very reasonably) not expecting to be in these conditions, sorry!

## Styleground As Entity Controller
a **global** controller which draws stylegrounds with a matching tag field as entities at the specified depth.

has the following variables:
* `Tag` - the styleground tag to affect.
* `Depth` - the visual depth the stylegrounds should be drawn at. higher values mean farther behind in the scene.

could maybe be considered a sort of "Styleground Depth Controller", the name is mostly for better technical accuracy and consistency with the Entity As Styleground Controller.

## Stylegrounds Above HUD Controller
a **global** controller which makes stylegrounds with the `sorbetHelper_drawAboveHud` tag draw above the HUD.

has the following variable:
* `Pause Behavior` - how pausing should affect the stylegrounds.
  * `Disable When Paused` - the stylegrounds will pause, and appear behind the pause menu.
  * `Update When Paused` - the stylegrounds will appear above the pause menu and continue updating.
  * `Pause Above` - the stylegrounds will pause, but still appear above the pause menu.

the Lönn plugin also contains a rough tutorial on setting the controller up built-in, with some misc info included.

> [!NOTE]
> minor but worth noting, stylegrounds above the hud will not be affected by any colorgrades, due to the fact that the hud itself is not affected by colorgrades either.

## Winged Strawberry Direction Controller
a **per-room** controller which allows changing the direction winged strawberries fly.