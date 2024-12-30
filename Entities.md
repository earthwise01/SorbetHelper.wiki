# sorbet helper wiki - Entities

wip unfinished somewhat detailed documentation/summary of sorbet helper's entities

this is so much workkkk ,,,

### Table of Contents
* [Strawberry (With Noded Return)](https://github.com/earthwise01/SorbetHelper/wiki/Entities#strawberry-with-noded-return)
* [Custom/Rainbow Lightbeam](https://github.com/earthwise01/SorbetHelper/wiki/Entities#customrainbow-lightbeam)
* [Resizable Waterfall](https://github.com/earthwise01/SorbetHelper/wiki/Entities#resizable-waterfall)
* [Dash and Touch Gate Blocks](https://github.com/earthwise01/SorbetHelper/wiki/Entities#dash-and-touch-gate-blocks)
* [Custom Falling Block](https://github.com/earthwise01/SorbetHelper/wiki/Entities#custom-falling-block)
* [Dash Falling Block](https://github.com/earthwise01/SorbetHelper/wiki/Entities#dash-falling-block)
* Crumble On Flag Block
* Flag Toggled Killbox
* Kill Zone
* Displacement Depth Fixer
* Displacement Effect Blocker
* Displacement Effect Area

> [!TIP]
> make sure to also check the tooltips in Lönn!

## Strawberry (With Noded Return)
A strawberry that when grabbed, places the player into a bubble and moves them along the curve defined by its nodes.<br>
Can be winged or have seeds (by adding more nodes).

By default periodically emits a few bubble particles to visually indicate that it bubbles the player, but this can be toggled for legacy consistency or personal preference. 

> [!TIP]
> if you'd rather the bubble just took madeline directly to her current spawn point instead of being more adjustable, try checking out [Lunatic Helper](https://gamebanana.com/mods/53692)'s strawberry with return instead!<br>
> note that currently [More Lönn Plugins](https://gamebanana.com/tools/12000) is required for it to show up in Lönn

## Custom/Rainbow Lightbeam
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

Uniquely also supports changing the static color of the lightbeam into a rainbow gradient, by enabling the `Rainbow` checkbox.<br>
By default this uses the same gradient as rainbow spinners (including support for [Rainbow Spinner Color Controllers](https://github.com/EverestAPI/ModResources/wiki/Helping-Hand-Entities#styleground-fade-controller)).<br>
Enabling the `Use Custom Rainbow Colors` checkbox and reopening the edit menu instead allows for the gradient to be specified per-lightbeam, with all of the same options as color controllers have.

## Resizable Waterfall
A custom waterfall combining the resizability and visuals of big waterfalls with the water/tile interactions of small waterfalls.

Has the following variables:
* `Color` - The color of the waterfall.
* `Detail Lines` - Whether the waterfall should have the extra detail lines found in big waterfalls, disabling this will make the waterfall appear closer in appearance to a small waterfall instead.
* `Wave Percent` - A number between 0 and 1 that determines the speed at which the waterfall falls.
* `Ignore Solids` - Whether the waterfall should collide with solid objects, such as tiles.
* `Depth` - The visual depth of the waterfall, higher values mean farther behind in the scene.<br>
(Note that this on its own will not affect the wavy displacement effect, unless used alongside a Displacement Depth Fixer.)

### More
so much more still why  help