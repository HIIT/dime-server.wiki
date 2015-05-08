

Installing the Mac Desktop logger
===================================

This document describes the installation of the OS X desktop logger.
The logger relies on a separate time-tracking application
[Timing](http://timingapp.com/) available on the Mac App Store.

Install Timing
--------------

[Timing](http://timingapp.com/) is available on the
[Mac App Store](http://itunes.apple.com/app/id431511738)
for 9.99 EUR.

Required Python modules
-----------------------

The following Python modules are required:

* requests:

	Macports: `sudo port install py27-requests`

	Homebrew:

Configuration
-------------

The logger is configured using the `user.ini` configuration file.  An
example is provided as `user.ini.example`:

    $ cp user.ini.example user.ini
	$ [your_favorite_editor] user.ini

There is also a second configuration file named `default.ini` for
default values, but it should not be modified directly.  Use
`user.ini` instead: all *non-list* configuration options in `user.ini`
take precedence over the defaults of `default.ini`. 

The configuration files are split into sections like `[Mysection]`.
Each configuration option is a key,value pair formatted as `key:
value`.  All extra whitespace is removed.

All lists in the configuration files use semicolons (`;`) to separate
list items.  For dictionary maps, the format is `A->B`.  Lists can
extend to multiple lines. An example:

	[Mysection]
	mylist: foo; bar;
	        baz
	mydict: keyone->valueone; keytwo->valuetwo

### [DEFAULT]

* `dimepath`: Path to DiMe root, e.g. `~/dime-server`.  This value can
  then be used in other configuration options as `%(dimepath)s`.
  **Required**

### [General]

* `hostname`: Determined automatically but can be overrided explicitly
  here.

### [DiMe]

* `server_url`: URL address of the used DiMe server. **Required**
* `username`: DiMe server username. **Required**
* `password`: DiMe server password. **Required**

### [Timing]

* `applescript_file`: Path to required AppleScript file. **Required**
* `timingfile`: Path to AppleScript output file. **Required**
* `datafile`: Path to an internal data file of the logger.  Will be
  created if does not exist. **Required**
* `usage_apps`: List of applications that cause UsageEvents. **Required**
* `modify_apps`: List of applications that cause ModifyEvents. **Required**
* `blacklist`: List of substrings in URLs to discard.  Can be used to
  blacklist files, directories, and websites from submission to DiMe.

