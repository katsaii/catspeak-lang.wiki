# Installing

The [releases](https://github.com/NuxiiGit/catspeak/releases) page offers a local package for GameMaker Studio 2 that can be installed by dragging the file into the IDE. Only `scr_catspeak` is strictly required in order for the library to be functional. However, additional scripts are included that extend parts of the library to support GML and JSON. Unit tests and examples are also included in order to verify the project is working correctly. If all the unit tests pass, a console message **"ALL CATSPEAK TESTS HAVE PASSED"** will be shown.

# Setting Up

In order for Catspeak to run processes, the both the `catspeak_start_frame` and `catspeak_update` functions must be called. It is recommended that `catspeak_start_frame` is included in the begin step event of a persistent controller object, in order to best estimate the start time of the current frame. Next, the `catspeak_update` function can be called in the end step evemt, in order to update active processes with any remaining frame time.

An example `obj_catspeak` controller is included in the installation. Feel free to use this or add your own.

# Minimum Working Example

TODO