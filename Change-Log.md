#####v4.0.1 *(06 January 2012)*
* Fixed: Flashing subtitles - if the end time of the current subtitle picture is beyond the start time of the next one the subtitle was set to zero length.
* Fixed: Resolution incorrectly read from the dvd ifo file in cases other than 720x576/720x480 16:9.
* Fixed: Incorrect (too short) subtitle duration for dvd subtitle frames using subtitle effects

***

#####v4.0.0 *(14 December 2009)*
* Added: "recent files" menu.
* Added: option "apply move settings" to conversion dialog that let's you choose whether to apply the existing "move all"settings or not when a new stream is loaded.
* Added: tooltip for the links in the HTML help. Also anchors inside the document are now supported.
* Added: chapter entries in context menu of built-in HTML help.
* Changed: BDSup2Sub is now open source (see integrated HTML help for details about repository and license)
* Changed: reworked built-in HTML help.
* Changed: output format is now persistent. Changed order of output formats in listbox.
* Changed: "move all" decodes/scales each frame before moving. Added a progress bar since this takes a little longer now.
* Changed: built-in HTML help can now be opened in external browser (via context menu). "copy" only enabled if text selected.
* Changed: the cancel button in the conversion dialog now cancels loading a stream.
* Fixed: moving subtitles that are cropped during import could result in erratic subtitle positions or inappropriate warnings.
* Fixed: conversion settings dialog didn't open when no subtitle was loaded and INI file was missing or the item convertResolution in the INI was either missing or set to false.
* Fixed: erasing the extension in the file browser of the export dialog could lead to erratic behavior if the path contained dots. Generally, path separators were ignored when stripping the extension from file names.

***

#####v3.9.9 *(15 November 2009)*
* Added: "auto" option for CLI switch "/fps:<x>,<y>", e.g. "/fps:auto,24p"
* Added: "/forceall" CLI switch to set/clear all forced flags
* Added: an application icon to get rid of that coffee cup
* Changed: reworked conversion dialog to allow setting/clearing of all forced flags via GUI
* Fixed: source FPS given via CLI was overwritten by FPS read from stream
* Fixed: source FPS detection for SUB/IDX and SUP/IFO was buggy and (nearly) always resulted in 24p