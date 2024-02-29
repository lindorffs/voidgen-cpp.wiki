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


		lua_register(this->lua_instance, "render_player", lua_player_render);
		lua_register(this->lua_instance, "render_direct", lua_render_direct);
# State Machine
		lua_register(this->lua_instance, "register_state", lua_register_lua_gamestate);
		lua_register(this->lua_instance, "set_state", lua_set_gamestate);
		lua_register(this->lua_instance, "update_player", lua_player_update);
		lua_register(this->lua_instance, "register_entity", lua_register_entity);
		lua_register(this->lua_instance, "update_entities", lua_update_entities);
		lua_register(this->lua_instance, "destroy_entity", lua_destroy_entity);
# Keyboard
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