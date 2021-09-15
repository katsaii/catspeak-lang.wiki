This page features on-line documentation for all public Catspeak functions.

***

### `catspeak_start_frame()`

Updates the time limit for updating Catspeak processes.

**Returns:** N/A

***

### `catspeak_update()`

Updates the catspeak manager if there is time remaining in the current frame. The start of the frame is determined by the instant when `catspeak_start_frame` is called.

**Returns:** N/A

***

### `catspeak_set_error_script(script_id_or_method)`

Sets the error handler for Catspeak errors.

| Name | Type | Description |
|:--- |:--- |:--- |
| script_id_or_method | method | The ID of the script to call upon encountering an error |

**Returns:** N/A

***

### `catspeak_set_max_iterations(iteration_count)`

Sets the maximum number of iterations a Catspeak process can perform before being stopped.

| Name | Type | Description |
|:--- |:--- |:--- |
| iteration_count | real | The number of maximum number of iterations to perform. Use `-1` for unlimited |

**Returns:** N/A

***

### `catspeak_set_frame_allocation(amount)`

Sets the maximum percentage of a game frame to spend processing.

| Name | Type | Description |
|:--- |:--- |:--- |
| amount | real | The percentage in the range 0-1 (0.5 = 50%) |

**Returns:** N/A

***

### `catspeak_set_frame_threshold(amount)`

Sets the threshold (as a percentage) for processing in the current frame. Processing will never continue beyond this point.

| Name | Type | Description |
|:--- |:--- |:--- |
| amount | real | The percentage in the range 0-1 (0.5 = 50%) |

**Returns:** N/A

***

### `catspeak_session_create()`

Creates a new Catspeak session and returns its ID.

**Returns:** real

***

### `catspeak_session_destroy(session_id)`

Destroys an existing catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to destroy |

**Returns:** N/A

***

### `catspeak_session_set_source(session_id, src)`

Destroys an existing catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| src | string | The source code to compile and evaluate |

**Returns:** N/A

***

### `catspeak_session_enable_global_access(session_id, enable)`

Enables access to global variables for this session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| enable | bool | Whether to enable this option |

**Returns:** N/A

***

### `catspeak_session_enable_instance_access(session_id, enable)`

Enables access to instance variables for this session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| enable | bool | Whether to enable this option |

**Returns:** N/A

***

### `catspeak_session_enable_implicit_return(session_id, enable)`

Enables implicit returns for this session. This makes the final expression statement be return value of the Catspeak script, if no explicit `return` statement is used.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| enable | bool | Whether to enable this option |

**Returns:** N/A

***

### `catspeak_session_enable_shared_workspace(session_id, enable)`

Makes all processes of this session use the same workspace.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| enable | bool | Whether to enable this option |

**Returns:** N/A

***

### `catspeak_session_add_constant(session_id, name, value)`

Inserts a new read-only global variable into the interface of this session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| name | string | The name of the variable |
| value | value | The value of the variable |

**Returns:** N/A

***

### `catspeak_session_add_function(session_id, name, script_id_or_method)`

Inserts a new function into to the interface of this session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| name | string | The name of the variable |
| script_id_or_method | method | The function to include under this variable |

**Returns:** N/A

***

### `catspeak_session_create_process(session_id, script_id_or_method)`

Spawns a new process from this session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to spawn a process for |
| script_id_or_method | method | The ID of the script to call upon completing the process |

**Returns:** N/A

***

### `catspeak_session_create_process_greedy(session_id)`

Spawns a new process from this session which is evaluated immediately. The result of the process is then returned by the function.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to spawn a process for |

**Returns:** value

***

### `catspeak_ext_json_session_create()`

Creates a new Catspeak session for parsing JSON objects.

**Returns:** real

***

### `catspeak_ext_json_parse(src)`

Eagerly parses a JSON string and returns its contents.

| Name | Type | Description |
|:--- |:--- |:--- |
| src | string | The source code to compile and evaluate |

**Returns:** value

***

### `catspeak_ext_session_add_gml_instances(session_id, [mode])`

Applies the instances interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_physics(session_id, [mode])`

Applies the physics interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_pointers(session_id, [mode])`

Applies the pointers interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_game(session_id, [mode])`

Applies the game interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_introspection(session_id, [mode])`

Applies the introspection interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_assets(session_id, [mode])`

Applies the assets interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_maths(session_id, [mode])`

Applies the maths interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_animation(session_id, [mode])`

Applies the animation interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_collections(session_id, [mode])`

Applies the collections interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_random(session_id, [mode])`

Applies the random interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_strings(session_id, [mode])`

Applies the strings interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_scripts(session_id, [mode])`

Applies the scripts interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_input(session_id, [mode])`

Applies the input interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_audio(session_id, [mode])`

Applies the audio interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_graphics(session_id, [mode])`

Applies the graphics interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_layers(session_id, [mode])`

Applies the layers interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_display(session_id, [mode])`

Applies the display interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_debug(session_id, [mode])`

Applies the debug interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_files(session_id, [mode])`

Applies the files interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_particles(session_id, [mode])`

Applies the particles interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A

***

### `catspeak_ext_session_add_gml_device(session_id, [mode])`

Applies the device interface to this Catspeak session.

| Name | Type | Description |
|:--- |:--- |:--- |
| session_id | real | The ID of the session to update |
| mode (optional) | real | The type of GML resource to include (one of `CATSPEAK_EXT_GML_FUNCTIONS` or `CATSPEAK_EXT_GML_CONSTANTS`) |

**Returns:** N/A