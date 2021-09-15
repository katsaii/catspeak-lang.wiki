Catspeak is a tiny modding language implemented in GML in order to be stable across many different export platforms. The language is designed be evaluated over multiple frames in order to avoid intentionally (or unintionally) freezing the game. In order to achieve this, both the compiler and virtual machine use a flat execution model; that is, no recursive descent parsing or tree-walk interpreters. This enables Catspeak programs to be passively compiled, executed, and paused at any time. Despite this, it is still possible for Catspeak scripts to be compiled and evaluated eagerly within a single step using the `catspeak_session_create_process_eager` function, if desired.

Included in this wiki are the following topics:

 - [Getting Started](./Getting-Started)
 - [Library Documentation](./Library-Documentation)
 - [Language Specification](./Language-Specification)
 - [Language Standard Library](./Language-Standard-Library)