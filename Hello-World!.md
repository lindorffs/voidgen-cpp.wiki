# VoidGEN Hello World

## pre_init.lua

VoidGEN initializes the engine with a file `pre_init.lua.`

This file should be used to register states and set global functions and variables. This file only ever executes once.

```
print("LUA Initialization Begin")
register_font("main_font", "main_font.ttf", 32)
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
	render_text("main_font", "Hello World!", screen_width/2,screen_height/2, 255, 255, 255, true)
end

function main_update()

end
```

The `main_update` function is called on every update tick. In this case, it does nothing.

The `main_render` function is called on every render tick. The `render_text` function renders a white string of text at the center of the screen.

The `main_load` and `main_unload` functions are used when the state machine is set to the `main` state, or set to a different state. In this case, they are empty.

## Required
A font file `main_font.ttf` is required in the same directory as the engine executable.

## Optional
A file `logo.png` is optional, and will be rendered before the `pre_init.lua` file is called and cleared after it has finished.

## Result
![image](https://github.com/lindorffs/voidgen-cpp/assets/37172070/091d5c08-a878-4ae3-8b8a-645c0520a1e3)
