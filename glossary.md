# sorbet helper documentation attempt
WIP

this is   harddd bweh



## overview

- **entities**
    - [strawberry with noded return](https://github.com/earthwise01/SorbetHelper/wiki/_new#strawberry-with-noded-return)
    - [custom/rainbow lightbeam](https://github.com/earthwise01/SorbetHelper/wiki/_new#customrainbow-lightbeam)
    - [resizable waterfall](https://github.com/earthwise01/SorbetHelper/wiki/_new#resizable-waterfall)
    - [dash and touch gate blocks](https://github.com/earthwise01/SorbetHelper/wiki/_new#dash-and-touch-gate-blocks)
    - [custom falling block](https://github.com/earthwise01/SorbetHelper/wiki/_new#custom-falling-block)
    - [dash falling block](https://github.com/earthwise01/SorbetHelper/wiki/_new#dash-falling-block)
    - crumble on flag block
    - flag toggled killbox
    - kill zone
    - displacement depth fixer
    - displacement effect blocker
    - displacement effect area
    - winged strawberry direction controller
    - stylegrounds above hud controller
    - return bubble controller
    - light cover controller
    - entity as styleground controller
    - styleground as entity controller

- **triggers**
    - minimal interact prompt
    - mini popup trigger

- **styleground effects**
    - parallax hi-res snow
    - hi-res godrays
    - spiral stars
    - entity as styleground renderer

- **decal registry**
    - sorbetHelper_lightCover
    - sorbetHelper_styleground

## entities

- #### strawberry with noded return
    - a strawberry which when grabbed, places madeline into a bubble and moves her along the curve defined by its nodes<br>
    - can be winged, have seeds (by adding more nodes), and can have the delay between grabbing the berry and being bubbled adjusted<br>
    - if you'd rather the bubble took madeline directly to her current spawn point instead of being more adjustable, try checking out [Lunatic Helper](https://gamebanana.com/mods/53692)'s strawberry with return instead (note that [More Lönn Plugins](https://gamebanana.com/tools/12000) is required for it to show up in Lönn)

- #### custom/rainbow lightbeam
    - a customizable lightbeam, with options for toggling visibility with a flag, changing the color, toggling the fade out on room transitions or when madeline is nearby, and more<br>
    - uniquely also supports making the "color" instead be a rainbow gradient across the lightbeam, either using the same settings as rainbow spinners or ones specified per lightbeam (with the same options as rainbow spinner color controllers from mhh)

- #### resizable waterfall
    - custom waterfall combining the resizability and visuals of big waterfalls with the water/tile interactions of small waterfalls
    - can have the extra visual detail lines toggled to make it look more like a larger small waterfall instead
    - visual depth and tile collision can be adjusted as well

- #### dash and touch gate blocks
    - a pair of entities combining the movement of switch gates with the visuals + activation methods of kevins and move blocks respectively
    - comes with a decent amount of options, such as setting a flag upon activation, making them able to go back and forth, changing which sides the blocks can be activated from, etc

- #### custom falling block
    - highly customizable falling block
    - has adjustable speed, acceleration, direction, and shake time + toggles for activating based on being stood on, grabbed, or static mover triggered + customizable depth and sfx, and more
    - also can even support gravity falling block switches from [Chrono Helper](https://gamebanana.com/mods/351933)

- #### dash falling block
    - falling block variant which falls upon being dashed into rather than when being grabbed or stood on
    - based on custom falling blocks internally, so supports all the same customization options!

- #### crumble on flag block
    - similar to a vanilla crumble wall on rumble, except it breaks depending on a flag instead of a rumble trigger, and will reappear if the flag is disabled again
    - has options for reversing flag activation behaviour, affecting attached static movers (spikes, springs, etc), disabling debris, visual depth, and sfx

- #### flag toggled killbox
    - same as a vanilla killbox, but flag toggled

- #### kill zone
    - invisible barrier which kills madeline on contact, can be flag toggled

- #### displacement depth fixer
    - makes the displacement effect from stuff like water or waterfalls either only affect stuff behind them, or even nothing other than themselves
    - could be useful for if you want to have fg decals in front of water not get distorted, have waterfalls not distort everything behind them, or do some other similar layering stuff
    - (for reference vanilla displacement doesn't care about depth and just affects everything both above and below itself)

- #### displacement effect blocker
    - completely blocks the wavy displacement effects produced by things like water, and optionally also the more burst-like displacement from things like strawberries pulsing or madeline dashing

- #### displacement effect area
    - 

- #### winged strawberry direction controller
    - changes the direction any winged strawberries in the room will fly!

- #### stylegrounds above hud controller
    - allows stylegrounds with the `sorbetHelper_drawAboveHud` tag to render above the hud!
    - only one controller is required per map, and has options for how affected stylegrounds should behave when the game is paused

- #### return bubble controller
    - 

- #### light cover controller
    - a
    - also comes in decal registry form!

- #### entity as styleground controller
    - marks entities with the specified class names to be drawn as if they were a styleground by an "entity as styleground renderer" styleground effect
    - could be nice for making already kinda "styleground-like entities" (summit clouds, big waterfalls, etc) actually properly look as if they were part of one
    - allows specifing a min and max depth which can restrict the controller to specific entities if you have multiple of the same type but with different depths
    - also comes in decal registry form!

- #### styleground as entity controller
    - draws stylegrounds with the specified tag as if they were entities
    - allows adjusting the visual depth layer the stylegrounds are drawn on

## triggers

- #### minimal interact prompt
    - swaps out the normal talk interaction prompt for a much more subtle one that slides in from the corner of the screen
    - could be nice for small interactable details that really don't need or want an obvious indicator floating above them

- #### mini popup trigger
    - spawns little customizable achievement like popups that slide in from the side of the screen for a bit
    - title, subtitle, icon, base color, accent color, and title color can all be adjusted
    - activation mode can be either OnPlayerEnter, OnFlagEnabled, or OnFlagDisabled  

## styleground effects

- #### parallax hi-res snow
    - an adaptation of the hi-res snow seen in the title screen/prologue start + end cutscenes/etc into a general effect usable in maps<br>
    - scrolls with the camera and is highly customizable

- #### hi-res godrays
    - godrays! but high resolution
    - comes with a lot of customization options, including replacing the regular godray visuals with any hi-res texture with is probably the main use case

- #### spiral stars
    - variation of the falling stars effect from ch2 that instead spirals inwards towards the center
    - decently customizable

- #### entity as styleground renderer

## decal registry

- #### sorbetHelper_lightCover
    - decal registry version of the light cover controller, makes decals block/cover any light touching them
    - has two optional attributes, `maximumDepth` and `minimumDepth`, which allow restricting the light cover to only affect decals with that range
        - defaults to `-1` and [uncapped], respectively, which makes only decals above madeline cover light
    - e.g. this makes decals with a depth anywhere in the range of `-100` to `-100000` (including `-100` and `-100000`) cover any light touching them
        ```xml
        <decal path="path/to/decal">
            <sorbetHelper_lightCover maximumDepth="-100" minimumDepth="-100000"/>
        </decal>
        ```

- #### sorbetHelper_styleground
    - 