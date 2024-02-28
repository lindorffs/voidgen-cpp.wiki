# VoidGEN Hello World

## pre_init.lua

VoidGEN initializes the engine with a file `pre_init.lua.`

This file should be used to register states and set global functions and variables. This file only ever executes once.

```
print("LUA Initialization Begin")
register_state("hello_world.lua", "main")

screen_width, screen_height = get_screen_dimensions()

set_state("main")
```

The `register_state` function loads .lua files for your game logic states. `hello_world.lua` is the Lua file that describes the state `main.`

`screen_width` and `screen_height` are set to the display window's current dimensions. VoidGEN initializes a 400x400 display window. Hello World does not cover changing this.

The `set_state` function sets the internal state machine to the `main` state defined in `hello_world.lua`

## hello_world.lua

The state machine uses a state name, in this case `main` to call four functions defined in Lua.

These functions are `name_load,` `name_unload,` `name_update,` and `name_render.`

This file is loaded when `register_state("hello_world.lua", "main")` is called, and should contain the following:

```
function main_load()
	print("Hello World Load!")
end

function main_unload()
	print("Hello World Unload!")
end

function main_render()
	render_text("Hello World!", screen_width/2,screen_height/2, 255, 255, 255)
end

function main_update()

end
```