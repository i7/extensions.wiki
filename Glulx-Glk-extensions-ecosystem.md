This page will list out the various Glulx/Glk features needed by Inform authors, along with the extensions which provide them, and the dependencies between them.

# Glk object recovery

When a game is restarted, restored, or a turn undone the game must ensure that it has correct references to the Glk objects which already exist. This is accomplished through providing an IdentifyGlkObject() function.

Provided by: Glulx Entry Points by Emily Short

# Text formatting

Provided by: Glulx Text Effects by Emily Short

# Windows

Provided by: Flexible Windows by Jon Ingold

Depends on: [Glk object recovery](#glk-object-recovery), [Text formatting](#text-formatting)