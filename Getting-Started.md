# Installing

The [releases](https://github.com/NuxiiGit/catspeak-lang/releases) page offers a local package for GameMaker Studio 2 that can be installed by dragging the file into the IDE. Only `scr_catspeak` is strictly required in order for the library to be functional. However, additional scripts are included that extend parts of the library to support GML and JSON. Unit tests and examples are also included in order to verify the project is working correctly. If all the unit tests pass, a console message **"ALL CATSPEAK TESTS HAVE PASSED"** will be shown.

# Setting Up

In order for Catspeak to run processes, both the `catspeak_start_frame` and `catspeak_update` functions must be called. It is recommended that `catspeak_start_frame` is included in the begin step event of a persistent controller object, in order to best estimate the start time of the current frame. Next, the `catspeak_update` function can be called in the end step event, in order to update active processes with any remaining frame time.

Alternatively, if the draw code of your application is expensive, `catspeak_update` can be included in the post-draw event in order to reserve more processing for drawing. This may cause problems if your object is marked as invisible, so be aware.

An example `obj_catspeak` controller is included in the installation. Feel free to use this or add your own.

# Minimum Working Example

The following example shows how to create a Catspeak session, and hence a process that is executed by the Catspeak Virtual Machine:

```js
// configure global Catspeak options
catspeak_set_frame_allocation(0.5); // compute for 50% of the frame if possible
catspeak_set_frame_threshold(0.75); // do not surpass 75% of the current frame

// create a new Catspeak session
var session = catspeak_session_create();

// set the source code of this Catspeak session
catspeak_session_set_source(session, @'
    countdown = 15000
    while countdown {
        if (countdown % 5000 == 0) {
            print countdown
        }
        countdown = countdown - 1
    }
');

// spawn a new process for this session
catspeak_session_create_process(session, function(_) {
    show_message("countdown complete!");
});
```