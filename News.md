## Version 5.1.2
Saturday, December 28, 2013

BDSup2Sub 5.1.2 has been released. This is a bugfix release that fixes a previously ignored command line option and the progress bar window not disappearing after reaching 100%.

* Fixed: --scale <x, y> command line option ignored
* Fixed: progress bar window remains open under certain conditions


## Version 5.1.1
Wednesday, January 09, 2013

BDSup2Sub 5.1.1 has been released. This is a bugfix release that fixes the Convert Resolution feature which got broken in v5.1.0.

* Fixed: Convert Resolution feature
* Fixed: error when ifo file extension is capitalized (as it is on any DVD)
* Fixed: double extension removal when exporting in the BDN format


## Version 5.1.0
Saturday, December 22, 2012

BDSup2Sub 5.1.0 has been released. This release brings easier installation for Linux and Mac OS X users and also better integration into the operating system.

* Added: deb installer package for Ubuntu Linux
* Added: Application Bundle for Mac OSX
* Added: keyboard accelerators for some common actions
* Changed: config file location follows the XDG Base Directory Specification on Linux and it is stored in a more appropriate location on Mac OSX and Windows
* Changed: do not show mnemonics on Mac OSX since they violate the principles of OS X Human Interface Guidelines
* Fixed: file dialog position when opened from the export dialog
* Fixed: application name incorrect on Mac OSX
* Fixed: Help menu is missing on Mac OSX
* Fixed: About and Quit menu is present in the Application menu and as a separate item on Mac OSX
* Fixed: the filename sometimes defaults to "null" in the file load dialog
* Fixed: non-existing default filename is shown sometimes in the file load dialog
* Fixed: Forced Flag setting in the Conversion Settings not working
* Fixed: error message when there is nothing to be exported (all subpictures are excluded or forced only export is active without any forced subpicture in the stream)
* Fixed: XML/PNG export references image files even if they were excluded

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

[BDSup2Sub v4.0.1-wdtv](https://raw.githubusercontent.com/wiki/mjuhasz/BDSup2Sub/downloads/BDSup2Sub-wdtv.jar) (for WDTV Live media player owners)