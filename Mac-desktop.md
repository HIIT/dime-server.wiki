

Installing the Mac Desktop logger
=================================

This document describes the installation of the OS X desktop logger.
The logger relies on a separate time-tracking application
[Timing](http://timingapp.com/) available on the Mac App Store.

Timing is able to track the open documents and websites on several
applications, such as *Safari* or *Google Chrome*. See the
[Timing FAQ](http://timingapp.com/faq.php) for a full list of
supported applications.

AppleScript is used to extract all events from Timing as a JSON
dump.  These events are then processed and sent to DiMe.

The logger is located at `DIMEROOT/loggers/desktop`.

Install Timing
--------------

[Timing](http://timingapp.com/) is available on the
[Mac App Store](http://itunes.apple.com/app/id431511738) for 9.99 EUR.
Contact Markus Koskela (*@helsinki.fi*) for a gift card. Note that you need to have an Apple ID linked to the Finnish App Store.

There is also a free version of Timing available [here](http://timingapp.com/), but it does not seem to work with the logger.

For Timing to properly gather data one needs to change the privacy
accessibility from System Preferences as follows:
go to System Preferences > Privacy > Accessibility > (Choose) TimingHelper (for allowing it to control 
your computer).

Required software
-----------------

### Python modules

The required Python modules can be installed in different ways
(MacPorts, Homebrew, pip, etc.).  Currently, the Python module `requests` is required: 

#### MacPorts: 

    sudo port install py27-requests

#### Homebrew:

    sudo brew install py

### Other software

#### MacPorts:

    sudo port install lynx poppler

#### Homebrew:

    brew install lynx poppler

INI-file configuration
----------------------

The logger is for the most part configured using the `user.ini`
configuration file.  An example is provided as `user.ini.example`:

    $ cp user.ini.example user.ini
	$ [your_favorite_editor] user.ini

There is also a second configuration file named `default.ini` for
default values, but it should not be modified directly.  Use
`user.ini` instead: all *non-list* configuration options in `user.ini`
take precedence over the defaults of `default.ini`. 

The configuration files are split into sections like `[Mysection]`.
Each configuration option is a *key,value* pair formatted as `key:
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

These should probably be modified:

* `usage_apps`: List of applications that cause UsageEvents. **Required**
* `modify_apps`: List of applications that cause ModifyEvents. **Required**
* `blacklist`: List of substrings in URLs to discard.  Can be used to
  blacklist files, directories, and websites from submission to DiMe.

These can probably be left as is:

* `applescript_file`: Path to required AppleScript file. **Required**
* `timingfile`: Path to AppleScript output file.  See *AppleScript
  configuration* below if this is changed. **Required**
* `datafile`: Path to an internal data file of the logger.  Will be
  created if does not exist. **Required**

The successful parsing of the configuration files can be checked with:

	$ ./timing2dime.py confonly

The command should finish without errors.

At this stage, the logger is ready to run:

	$ ./timing2dime.py

The logger should finish after a while with the final output being
something like this:

	Processed 755 entries, submitted 8 entries
	Found 19 unlogged applications:
	 [Mendeley Desktop] [BetterSnapTool] [Slack] [Archive Utility] ...
	Finishing the timing2dime.py logger on Mon May 11 10:44:13 2015

The logged items can then be found on the *Data log* tab on the DiMe
dashboard. 

### Other commands

#### Status

The status of the logger can be queried with:

	$ ./timing2dime.py status

#### Unlogged applications

As shown above, the unlogged applications are listed on the end of the
logger output.  The following command can be used to check what
Timing is logging for a certain application, say *Slack*:

	$ ./timing2dime.py showjson="Slack"

If the logged information seems useful, the application can then be
added to either `usage_apps` or `modify_apps` to start DiMe logging.
(For *Slack* it is not.)


Launchd configuration
---------------------

The logger can be set to run at regular intervals using the *launchd*
process manager.  Examples for the logger and for a status notifier
for it are provided as `timing2dime.plist.example` and
`timing2dime-status.plist.example`:

    $ cp timing2dime.plist.example timing2dime.plist 
	$ [your_favorite_editor] timing2dime.plist

    $ cp timing2dime-status.plist.example timing2dime-status.plist 
	$ [your_favorite_editor] timing2dime-status.plist

The DiMe root path should be entered to the values of both
`Program`/`ProgramArguments` and `WorkingDirectory`.  It is also
possible to modify the `StartInterval` values.

The scripts can be added to *launchd* as follows: (The first command
checks the validity of the scripts.)

    $ plutil -lint timing2dime.plist timing2dime-status.plist
	$ cp timing2dime.plist timing2dime-status.plist ~/Library/LaunchAgents
	$ launchctl load ~/Library/LaunchAgents/timing2dime.plist
	$ launchctl load ~/Library/LaunchAgents/timing2dime-status.plist

Success can be verified with

	$ launchctl list | grep hiit

which should output something like:

	-	0	fi.hiit.dime.timing2dime-status
	-	0	fi.hiit.dime.timing2dime

The logger and the status notifier can now be started also manually with:

	$ launchctl start fi.hiit.dime.timing2dime
	$ launchctl start fi.hiit.dime.timing2dime-status


Optional: AppleScript configuration
-----------------------------------

If needed, the `timing.scpt` is to be edited with *AppleScript
Editor*.  In particular, the full path of the **export** file should
match the `timingfile` configuration option above.

Also, by default `timing.scpt` extracts events from the previous seven
days.  This can also be modified on the line containing **first day**.
