

Installing the Browser logger
=============================

This document describes the installation of the cross-platform browser
history logger for Windows, OS X, or Linux.  Note however that
on Linux and OS X there are also platform-specific desktop
loggers for these platforms that include browser logging:

- [Linux desktop logger](https://github.com/HIIT/dime-server/wiki/Linux-desktop)
- [Mac desktop logger](https://github.com/HIIT/dime-server/wiki/Mac-desktop)

The logger utilizes the browser-specific history files, and supports
Google Chrome, Chromium, and Firefox. 

The logger is located at `DIMEROOT/loggers/desktop`.

Required software
-----------------

The following software is needed: Python 2.7, `requests` and `Beautiful Soup` modules for Python, and Lynx.

### Windows

#### Python

Download latest Python 2 release from
https://www.python.org/downloads/windows/ and install it to the
default location `C:\Python27`.

#### Required Python modules

The following Python modules are required:

* requests: `c:\Python27\scripts\pip install requests`
* Beautiful Soup

#### Lynx

Download Lynx *(Latest built with curses (not color-style))* from
http://invisible-island.net/lynx and install it to the default
location: `C:\Program Files (x86)\Lynx - web browser`.

Test running Lynx.  If an error message appears about missing `.dll`
libraries, install *Win32 OpenSSL Light* from
http://slproweb.com/products/Win32OpenSSL.html .  During the
installation, copy the OpenSSL libraries to the system directory.

### OS X

It is currently recommended to use MacPorts to install the necessary components.  Homebrew and separate installs are also possible.

#### MacPorts

    sudo port install lynx py27-requests py27-beautifulsoup

Configuration
-------------

The logger is configured using the `user.ini` configuration file.  An
example is provided as `user.ini.example`.

Copy `user.ini.example` as `user.ini`, and edit the latter with your
favorite text editor.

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

### [Chrome/Chromium/Firefox]

These browser logging components are independent and can be used
simultaneously.  They probe the browser-specific history file at
regular intervals and send new items to DiMe.

All have the following configuration options:

* `use`: Whether to use this particular logger.
* `history_file`: Path and filename of the history file. **Required**
* `interval`: Update interval in seconds.
* `nevents`: Number of most-recent items in the browser history to
  consider. This is can be increased if the server is unreachable for
  longer periods of time.
* `blacklist`: List of substrings in URLs to discard.  Can be used to
  blacklist websites from submission to DiMe.



Startup
-------

The logger can be started with:

### Windows

	C:\Python27\python.exe browser2dime.py

### OS X & Linux

        ./browser2dime.py
