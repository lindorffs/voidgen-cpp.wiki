# THIS PAGE IS A WORK IN PROGRESS

`local cx=0`
`local cy=0`

`local tile_size = 64`
`local tile_count = 1`
`local ts_width = 10`
`local ts_height = 10`

`local level_height = 100`
`local level_width = 100`

`local tick = 1`

`local level = {}`

`local level = {}`

`function topdownlevel_load()`
	`local tile_count = 1`
	`register_texture("sci_fi_ts", "./assets/images/tileset/sci_fi_custom.png")`
	`for y=0,ts_height-1 do`
		`for x=0,ts_width-1 do`
			`register_sub_texture("tid_"..tostring(tile_count), "sci_fi_ts", tile_size, tile_size, x * tile_size, y * tile_size)`
			`tile_count = tile_count + 1`
		`end`
	`end`
	`local f = io.open("./assets/levels/test.lvl", "r" )`
	`for y=1,100 do`
		`level[y] = {}`
		`local t = {}`
		`local line = f:read("*line")`
		`for str in string.gmatch(line, "([^,]+)") do`
			`table.insert(t, tonumber(str))`
		`end`
		`level[y] = t`
		`--print(t)`
	`end`
	`f:close()`
`end`

`function topdownlevel_unload()`
	`for i=1,tile_count do`
		`destroy_sub_texture("tid_"..tostring(tile_count))`
	`end`
	`destroy_texture("sci_fi_ts")`
`end`

`function topdownlevel_render()`
	`local current_tile = 1`
	`for y=1,100 do`
		`for x=1,100 do`
			`render_direct("tid_"..tostring(level[y][x]), (x-1) * tile_size - cx, (y-1) * tile_size - cy, tile_size, tile_size, false,0)`
		`end`
	`end`
`end`

`function topdownlevel_update()`

`end`
