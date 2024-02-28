# VoidGEN Hello World

## pre_init.lua

```
print("LUA Initialization Begin")
register_texture("player", "./player.png")
register_texture("other_texture", "./player.png")
register_state("hello_world.lua", "main")

screen_width, screen_height = get_screen_dimensions()

set_state("main")
```

## hello_world.lua

```
function main_load()
	register_entity("other_texture", "other_entity", 100, 100)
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

## Required
A font file `main_font.ttf` is required in the same directory as the engine executable, even if you are not rendering text.
One image file `player.png` is required.
## Optional
A file `logo.png` is optional, and will be rendered before the `pre_init.lua` file is called and cleared after it has finished.

## Result
![image](https://github.com/lindorffs/voidgen-cpp/assets/37172070/0c44d02e-f823-466a-b0f8-afe2ce67b29b)

