# Sorbet Helper Entities

wip unfinished somewhat detailed documentation/summary of sorbet helper's entities

bweh this is so much workkkk

### Table of Contents
* Entities
  - [Strawberry (With Noded Return)](https://github.com/earthwise01/SorbetHelper/wiki/Entities#strawberry-with-noded-return)
  - [Custom/Rainbow Lightbeam](https://github.com/earthwise01/SorbetHelper/wiki/_new#customrainbow-lightbeam)
  - [Resizable Waterfall](https://github.com/earthwise01/SorbetHelper/wiki/_new#resizable-waterfall)
  - [Dash and Touch Gate Blocks](https://github.com/earthwise01/SorbetHelper/wiki/_new#dash-and-touch-gate-blocks)
  - [Custom Falling Block](https://github.com/earthwise01/SorbetHelper/wiki/_new#custom-falling-block)
  - [Dash Falling Block](https://github.com/earthwise01/SorbetHelper/wiki/_new#dash-falling-block)
  - Crumble On Flag Block
  - Flag Toggled Killbox
  - Kill Zone
  - Displacement Depth Fixer
  - Displacement Effect Blocker
  - Displacement Effect Area
* Controllers
  * Return Bubble Controller
  * Light Cover Controller
  * Entity As Styleground Controller
  * Styleground As Entity Controller
  * Stylegrounds Above HUD Controller
  * Winged Strawberry Direction Controller

# Entities

### Strawberry (With Noded Return)
A strawberry that when grabbed, places the player into a bubble and moves them along the curve defined by its nodes.

Can be winged and have seeds (by adding more nodes).<br>
By default periodically emits a few bubble particles to visually indicate that it bubbles the player, but this can be toggled for legacy compatibility or personal preference. 

> [!TIP]
> if you'd rather the bubble just took madeline directly to her current spawn point instead of being more adjustable, try checking out [Lunatic Helper](https://gamebanana.com/mods/53692)'s strawberry with return instead!<br>
> note that currently [More Lönn Plugins](https://gamebanana.com/tools/12000) is required for it to show up in Lönn

### Custom/Rainbow Lightbeam
A customizable lightbeam.

Has the following base variables:
* `Rotation` - The rotation of the lightbeam.
* `Color` - The color of the lightbeam.
* `Alpha` - The alpha of the lightbeam.
* `Depth` - Determines what visual layer the lightbeam should be on, higher values mean farther behind in the scene. Does not affect the particles.
* `Texture` - The texture of the lightbeam.
* `No Particles` - Whether the lightbeam emits particles.
* `Fade When Near` - Whether the lightbeam fades out when the player is close to it.
* `Fade On Transition`- Whether the lightbeam fades out during screen transitions.
* `Flag` - A session flag that needs to be set in order for the lightbeam to be activated. Leaving this empty causes the lightbeam to always be active.
* `Invert Flag` - Inverts flag behavior so that the lightbeam will be active only when the flag is disabled, rather than when it is enabled.
* `Flag Fade Time` - The time (in seconds) the lightbeam takes to fade in or out according to the flag.

Uniquely also supports replacing the static color of the lightbeam with a rainbow gradient, by enabling the `Rainbow` checkbox.<br>
By default this uses the same smooth gradient as rainbow spinners (including support for [Rainbow Spinner Color Controllers](https://github.com/EverestAPI/ModResources/wiki/Helping-Hand-Entities#styleground-fade-controller)).<br>
Enabling the `Use Custom Rainbow Colors` checkbox and reopening the settings menu allows for the gradient to be specified per-lightbeam, with all of the same options as color controllers have.

### Resizable Waterfall
A custom waterfall combining the resizability and visuals of big waterfalls with the water/tile interactions of small waterfalls.

Has the following variables:
* `Color` - The color of the waterfall.
* `Lines` - Whether the waterfall should have the extra detail lines found in big waterfalls, disabling this will make the waterfall appear closer in appearance to a small waterfall instead.
* `Ignore Solids` - Whether the waterfall should collide with solid objects, such as tiles.
* `Depth` - The visual depth of the waterfall, higher values mean farther behind in the scene.<br>
Note that this on its own will not affect the wavy displacement effect, unless used alongside a Displacement Depth Fixer.

### More
so much more still why  help

## Controllers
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

### Return Bubble Controller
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

### Light Cover Controller
A **class name** controller which makes affected entities cover up any light touching them.

Has the following variables:
* `Alpha` - How strong the light cover is.
* See the description for **class name** controllers.

Also available in [Decal Registry](https://github.com/EverestAPI/Resources/wiki/Decal-Registry) form as the [`<sorbetHelper_lightCover/>`](https://github.com/EverestAPI/Resources/wiki/Decal-Registry#sorbet-helper) attribute.

### Entity As Styleground Controller
A **class name** controller which allows affected entities to be drawn as a styleground layer.

Will *not* work correctly just on its own, but rather requires the map to have an `Entity As Styleground Renderer` styleground with a matching tag field.

Also available in [Decal Registry](https://github.com/EverestAPI/Resources/wiki/Decal-Registry) form as the [`<sorbetHelper_styleground rendererTag=""/>`](https://github.com/EverestAPI/Resources/wiki/Decal-Registry#sorbet-helper) attribute.<br>
This still has the same requirement of a matching `Entity As Styleground Renderer` (though note that a controller isn't required when using the decal registry attribute).

> [!TIP]
> expect to potentially broken behavior sometimes, especially if you're using this with an entity with particularly complex rendering-<br>
> this is likely not the fault of either me or whoever made the entity, but just a consequence of it (very reasonably) not expecting to be in these conditions, sorry!

### Styleground As Entity Controller
A **global** controller which draws stylegrounds with a matching tag field as entities at the specified depth.

Has the following variables:
* Tag - The styleground tag to affect.
* Depth - The visual depth the stylegrounds should be drawn at. Higher values mean farther behind in the scene.

Could maybe be considered a sort of "Styleground Depth Controller", the name is mostly for technical accuracy and consistency with the Entity As Styleground Controller.

### Stylegrounds Above HUD Controller
A **global** controller which makes stylegrounds with the `sorbetHelper_drawAboveHud` tag draw above the HUD.

Has the following variable:
* Pause Behavior - How pausing should affect the stylegrounds.
  * Disable When Paused - The stylegrounds will pause, and appear behind the pause menu.
  * Update When Paused - The stylegrounds will appear above the pause menu and continue updating.
  * Pause Above - The stylegrounds will pause, but still appear above the pause menu.

The Lönn plugin also contains a rough tutorial on setting the controller up, with a few more miscellaneous details included.

> [!NOTE]
> somewhat unintuitively, stylegrounds above the hud cannot be affected by any colorgrades, due to the fact that the hud itself is not affected by colorgrades either.

### Winged Strawberry Direction Controller
A **per-room** controller which allows changing the direction winged strawberries fly.