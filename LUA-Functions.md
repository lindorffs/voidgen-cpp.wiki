# Display
**`get_screen_dimensions()`**

Returns `(screen_width, screen_height)`
**`set_screen_dimensions(w, h)`**

Sets the current windows dimensions to `w, h`
# Textures
**`register_texture(texture_id, file_path)`**

Creates a texture with `id=texture_id` from the image at `file_path`

**`register_sub_texture(sub_texture_id, origin_texture_id, w, h, x, y)`**

Creates a sub texture from the texture with `texture_id.` The sub_texture_id acts as a standard texture_id and renders from the texture with the origin texture id.

# Rendering
**`render_text(text, x, y, r, g, b)`**

Renders the string `text` centered at `x, y` with the color of `r, g, b.`

**`render_direct(texture_id, x, y, w, h, rotation)`**

Renders the texture with `texture_id` with dimensions `w, y` centered at `x, y` and rotated `rotation` degrees.

**`render_player()`**

Renders the player using the engine's built-in render function. The player will be rendered at the center of the screen, with rotation if direct movement is set, and without rotation if it is not.

**`render_entities()`**

Renders all existing entities using the engine's built-in render function. The entities will be rendered relative to the player's world `x, y`, and the player's position at the center of the screen. If direct movement is set on the entities, they will render with rotation. If it is not, it will render without rotation.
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

Uses the in-engine update function to apply velocity to the entity's in-world position. _most likely unused_

# Keyboard
**`is_key_pressed(key)`** *should be names `was_key_pressed(key)`*

Takes *key* [a string such as "W" or "LEFT" or "F1"] and returns if it was pressed this tick.

**`is_key_down(key)`**

Takes a *key* [a string such as "W" or "LEFT" or "F1"] and returns if it is currently pressed down.


		lua_register(this->lua_instance, "is_key_pressed", lua_get_key_pressed);
		lua_register(this->lua_instance, "is_key_down", lua_get_key_down);

		lua_register(this->lua_instance, "set_far_background", lua_load_background_far);
		lua_register(this->lua_instance, "render_far_background", lua_render_background_far);
		lua_register(this->lua_instance, "render_entities", lua_render_entities);
		
		//lua_register(this->lua_instance, "set_entity_velocity", lua_entity_set_velocity);
		lua_register(this->lua_instance, "get_entity_velocity_angle", lua_entity_get_velocity_angle);
		lua_register(this->lua_instance, "get_entity_velocity", lua_entity_get_velocity);
		lua_register(this->lua_instance, "set_entity_position", lua_entity_set_position);
		lua_register(this->lua_instance, "get_entity_position", lua_entity_get_position);
		lua_register(this->lua_instance, "set_entity_rotation", lua_entity_set_rotation);
		lua_register(this->lua_instance, "get_entity_rotation", lua_entity_get_rotation);
		lua_register(this->lua_instance, "set_entity_direct_movement", lua_entity_set_direct_movement);
		lua_register(this->lua_instance, "entity_force_forward", lua_entity_apply_forward_force);
		lua_register(this->lua_instance, "entity_set_texture", lua_entity_set_texture);
		lua_register(this->lua_instance, "entity_reset_texture", lua_entity_reset_texture);