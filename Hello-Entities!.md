# VoidGEN Hello Entities!

## pre_init.lua

`register_texture("player", "./player.png")` and `register_texture("other_texture", "./player.png")` are used to register the textures for the player.

```
print("LUA Initialization Begin")
register_texture("player", "./player.png")
register_texture("other_texture", "./player.png")
register_state("hello_entity.lua", "main")

screen_width, screen_height = get_screen_dimensions()

set_state("main")
```

## hello_entity.lua

The `register_entity("other_texture", "other_entity", 100, 100)` call creates a new entity in the world. The first argument is the entity's texture id, followed by the entity id and the x position and y position in the world.

`set_entitiy_rotation("other_entity", 90)` sets the rotation of `other_entity` to 90 degrees.

`set_entity_direct_movement("player", true)` forces the player movements keys to apply direct movement instead of velocity-based movement.

`destroy_entity("other_entity")` ensures the entity created in the load function does not exist if this state is unloaded.

```
function main_load()
	register_entity("other_texture", "other_entity", 100, 100)
	set_entitiy_rotation("other_entity", 90)
	set_entity_direct_movement("player", true)
end

function main_unload()
	destroy_entity("other_entity")
end

function main_render()
	render_entities()
	render_player()
end

function main_update()
	update_player()
end

```

The `render_entities()` call renders all existing entities EXCEPT for the player.
The `render_player()` call renders the player.

The `update_player()` call updates the player, handling movement input.

## Required
A font file `main_font.ttf` is required in the same directory as the engine executable, even if you are not rendering text.
One image file `player.png` is required.
## Optional
A file `logo.png` is optional, and will be rendered before the `pre_init.lua` file is called and cleared after it has finished.

## Result
![image](https://github.com/lindorffs/voidgen-cpp/assets/37172070/1e9c793e-6d53-463a-af1c-15e42a80fdf9)

Pressing `w a s d` will move the player. The view is always centered on the player's position.
![image](https://github.com/lindorffs/voidgen-cpp/assets/37172070/b51e022a-7962-4938-87c3-6126964826ef)
