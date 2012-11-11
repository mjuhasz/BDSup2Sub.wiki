## Version 5.0.0
Sunday, November 11, 2012

BDSup2Sub 5.0.0 has been released. This is a major release.

Changes:
* Added: new command-line interface
* Added: support for Ubuntu 12.04 Ambiance theme
* Added: JDK 1.7 support
* Added: documentation updated and moved to GitHub Wiki
* Changed: open a sup file as dvd sup if there is an ifo with the same name next to it
* Changed: default language code is set to English
* Fixed: incorrect timings with certain blu-ray subtitle files
* Fixed: flashing/disappearing blu-ray subtitles with XBMC (mimic the eac3to behaviour)
* Fixed: error when opening an idx/sub vobsub file with a subtitle stream id greater than 15
* Fixed: the most recently opened file is not the first one in the Recent Files menu
* Fixed: non-existing files in the Recent Files menu
* Fixed: accessibility. Default buttons are pre-focused and unique mnemonics are used to access functions on the UI with keyboard.

[[Download]]

## Version 4.0.1
Friday, February 24, 2012

BDSup2Sub 4.0.1 has been released. This is a bugfix release.

Changes:
* Fixed: Flashing subtitles - if the end time of the current subtitle picture is beyond the start time of the next one the subtitle was set to zero length.
* Fixed: Resolution incorrectly read from the dvd ifo file in cases other than 720x576/720x480 16:9.
* Fixed: Incorrect (too short) subtitle duration for dvd subtitle frames using subtitle effects

[[Download]]

WDTV Live users: I have also updated the version that has the workaround for the [WDTV Live vobsub subtitle handling bug](http://sw-planet.blogspot.com/2011/07/wdtv-live-subtitle-issues.html).

[BDSup2Sub v4.0.1-wdtv](https://github.com/downloads/mjuhasz/BDSup2Sub/BDSup2Sub-wdtv.jar) (for WDTV Live media player owners)
