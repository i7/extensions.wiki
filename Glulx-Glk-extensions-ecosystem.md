This page will list out the various Glulx/Glk features needed by Inform authors, along with the extensions which provide them, and the dependencies between them.

[intfiction.org forum discussion](http://www.intfiction.org/forum/viewtopic.php?f=7&t=19605)

# Events

A system is needed to access the Glk event loop. There could be different ways of handling this.

Provided by: Glulx Entry Points by Emily Short

# Feature (gestalt) checking

Phrases to check whether the interpreter supports various features

Provided by: Glulx Entry Points by Emily Short

# Glk object recovery

When a game is restarted, restored, or a turn undone the game must ensure that it has correct references to the Glk objects which already exist. This is accomplished through providing an IdentifyGlkObject() function.

Provided by: [Glk object recovery by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Glk%20object%20recovery.i7x)

# Input control

Many things should be possible:
 - input from different windows
 - cancelling and resuming line input
 - converting types of input
 - input echoing

Provided by: Unified Glulx Input by Andrew Plotkin

# Text formatting

Provided by: Glulx Text Effects by Emily Short

# Windows

Provided by: Flexible Windows by Jon Ingold

Depends on: [Events](#events), [Glk object recovery](#glk-object-recovery), [Text formatting](#text-formatting)