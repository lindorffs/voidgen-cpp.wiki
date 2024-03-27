# This page is out of date.

# Display
**`get_screen_dimensions()`**

Returns `(screen_width, screen_height)`

**`set_screen_dimensions(w, h)`**

Sets the current windows dimensions to `w, h`
# Textures & Fonts
**`register_texture(texture_id, file_path)`**

Creates a texture with a texture id of `texture_id` from the image at `file_path`

**`register_sub_texture(sub_texture_id, origin_texture_id, w, h, x, y)`**

Creates a sub-texture from the texture with texture id `origin_texture_id.` The `sub_texture_id` acts as a standard texture_id and renders from the texture with the origin texture id at the offset of `x, y`, and a width of `w, h`.

**`register_font(font_id, file_path,  size)`**

Loads a font from `file_path` with a size of `size` and a font id of `font_id.`

# Rendering
**`render_text(font_id, text, x, y, r, g, b)`**

Renders the string `text` using the font with id `font_id` centered at `x, y` with the color of `r, g, b.`

**`render_direct(texture_id, x, y, w, h, rotation)`**

Renders the texture with `texture_id` with dimensions `w, y` centered at `x, y` and rotated `rotation` degrees.

**`render_player()`**

Renders the player using the engine's built-in render function. The player will be rendered at the center of the screen, with rotation if direct movement is set, and without rotation if it is not.

**`render_entities()`**

Renders all existing entities, except the player, using the engine's built-in render function. The entities will be rendered relative to the player's world `x, y`, and the player's position at the center of the screen. If direct movement is set on the entities, they will render with rotation. If it is not, it will render without rotation.

## undocumented

**`render_line`**

**`render_rect`**
# State Machine
**`register_state(source_lua_file, state_name)`**

Loads the `source_lua_file` and registers a state with `state_name.`

**`set_state(state_name)`**

Sets the current state to `state_name.`

# Entities
**`register_entity(texture_id, entity_id, x, y)`**

Creates an entity using `texture_id` with an id of `entity_id` at the world position `x, y.`

**`destroy_entity(entity_id)`**

Destroys the entity with the id `entity_id.`

**`update_entities()`**

Uses the in-engine update function to apply velocity to all entity's, except the player, in-world position. _most likely unused_

**`get_entity_velocity_angle(entity_id)`**

Returns the angular value of the entity with id `entity_id`s velocity vector in degrees (centered at 0,0), or 0.

**`get_entity_velocity(entity_id)`**

Returns the entity with id `entity_id`s velocity vector as two floats.

**`set_entity_position(entity_id, x, y)`**

Sets the entity with id `entity_id`s position to world position `x, y.`

**`get_entity_rotation(entity_id)`**

Returns the entitiy with id `entity_id's` position as degrees.

**`set_entity_direct_movement(entity_id, bool)`**

Sets the entity with entity id `entity_id` to use or not use direct movement. Direct movement is a direct adjustment to the players x, y. Non-direct movement uses velocity, and the player can increase or decrease velocity towards a direction by rotating towards it and thrusting or reversing.

**`entity_force_forward(entity_id, force)`**

Increases the entities velocity towards its current rotation by `force.` This is not mass bassed. There is no mass.

**`entity_set_texture(entity_id, texture_id)`**

Sets the entity with entity id `entity_id`s texture_id to `texture_id.`

**`entity_reset_texture(entity_id)`**

Resets the entity with entity id `entity_id` back to its default texture.

# Keyboard & Mouse
**`is_key_pressed(key)`** *should be names `was_key_pressed(key)`*

Takes *key* [a string such as "W" or "LEFT" or "F1"] and returns if it was pressed this tick.

**`is_key_down(key)`**

Takes a *key* [a string such as "W" or "LEFT" or "F1"] and returns if it is currently pressed down.
		
## Undocumented

``
		lua_register(this->lua_instance, "get_mouse_position", lua_get_mouse_position);
		lua_register(this->lua_instance, "is_mouse_pressed", lua_get_mouse_pressed);
		lua_register(this->lua_instance, "was_mouse_pressed", lua_was_mouse_pressed);
		lua_register(this->lua_instance, "was_mouse_released", lua_was_mouse_released);
		lua_register(this->lua_instance, "get_mouse_scrolled", lua_get_mouse_wheel);``