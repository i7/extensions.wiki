This page will list out the various Glulx/Glk features needed by Inform authors, along with the extensions which provide them.

[intfiction.org forum discussion](http://www.intfiction.org/forum/viewtopic.php?f=7&t=19605)

# Glulx and Glk definitions

Definitions of the object and value kinds needed by other extensions

Provided by:
- [Glulx Definitions by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Glulx%20Definitions.i7x)

# Testing interpreter features (gestalts)

Phrases to check whether the interpreter supports various features

Provided by:
- [Glulx Definitions by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Glulx%20Definitions.i7x)

# Glk object recovery

When a game is restarted, restored, or a turn undone the game must ensure that it has correct references to the Glk objects which already exist. This is accomplished through providing a GGRecoverObjects() function.

Provided by:
- [Glk Object Recovery by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Glk%20Object%20Recovery.i7x)

# Events

A system is needed to access the Glk event loop. There could be different ways of handling this.

Provided by:
- [Glk Events by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Glk%20Events.i7x)
- [Glulx Entry Points by Emily Short](https://github.com/i7/extensions/blob/master/Emily%20Short/Glulx%20Entry%20Points.i7x) (legacy system)

# Input control

Many things should be possible:
 - input from different windows
 - cancelling and resuming line input
 - converting types of input
 - input echoing

Provided by:
- [Unified Glulx Input by Andrew Plotkin](https://github.com/erkyrath/i7-exts/blob/master/Unified%20Glulx%20Input.i7x)

# Text formatting

Provided by:
- [Glulx Text Effects by Emily Short](https://github.com/i7/extensions/blob/master/Emily%20Short/Glulx%20Text%20Effects.i7x)
- [Glk Text Formatting by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Glk%20Text%20Formatting.i7x)

# Hyperlinks

Provided by:
- Gavin Lambert's system:
  - [Hyperlinks by Gavin Lambert](https://github.com/i7/extensions/blob/master/Gavin%20Lambert/Hyperlinks.i7x)
  - [Inline Hyperlinks by Gavin Lambert](https://github.com/i7/extensions/blob/master/Gavin%20Lambert/Inline%20Hyperlinks.i7x)
- [Hyperlinks by Dannii Willis](https://github.com/i7/extensions/blob/master/Dannii%20Willis/Hyperlinks.i7x) (extremely minimal and not really supported)

# Windows

Provided by:
- [Flexible Windows by Jon Ingold](https://github.com/i7/extensions/blob/master/Jon%20Ingold/Flexible%20Windows.i7x)
- [Simple Graphical Window by Emily Short](https://github.com/i7/extensions/blob/master/Emily%20Short/Simple%20Graphical%20Window.i7x)

# Graphics

Provided by:
- [Simple Graphical Window by Emily Short](https://github.com/i7/extensions/blob/master/Emily%20Short/Simple%20Graphical%20Window.i7x)