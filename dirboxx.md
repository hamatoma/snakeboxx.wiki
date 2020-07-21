# Intro
The command dirboxx informs about files and directories.

# Essentials

~~~
dirboxx <global-opts> <mode> [<options>]
<mode>:
  extrema [<what> [<directory>]] [<options>]
    Find the oldest, youngest, largest, smallest files.
    <what>: 'all' or a comma separated list of requests: o or oldest, y or youngest, l or largest, s or smallest
    <directory>: the base directory for searching. Default: the current directory
    <option>:
      --count=<count>
        max. count of elements in the extrema list
      --min-length=<size>
        relevant for "smallest": only file larger than <size> will be inspected
Examples:
dirboxx extrema o,y,l
dirboxx extrema oldest,largest /home --exclude-dir=.git
~~~
# help
~~~
dirboxx <global-opts> <mode> [<options>]
  Searching and modifying in text files.
  <global-opt>:
  -c<dir> or --config-directory=<dir>
    the directory containing the configuration file
  -r or --run-time
    the runtime will be displayed at the end of the program
  --test-source=<dir>
    a directory used for unit tests
  --test-target=<dir>
    a directory used for unit tests
  -v<level> or --verbose-level=<level>
    sets the amount of logs: only log messages with a level <= <level> will be displayed
<mode>:
  build-config
    Creates a useful configuration file.
  
    Describes the syntax and the meaning of the rules
  extrema [<what> [<directory>]] [<options>]
    Find the oldest, youngest, largest, smallest files.
    <what>: 'all' or a comma separated list of requests: o or oldest, y or youngest, l or largest, s or smallest
    <directory>: the base directory for searching. Default: the current directory
    <option>:
      --count=<count>
        max. count of elements in the extrema list
      --min-length=<size>
        relevant for "smallest": only file larger than <size> will be inspected
  help [<pattern-mode> [<pattern-submode>]]
    Prints a description of the application
    <pattern-mode>
      if given: each mode is listed if the pattern matches
    <pattern-submode>:
      if given: only submodes are listed if this pattern matches
  install
    Installs the application.
  uninstall [--service=<servicename>]
    Removes the application.
  version
    Prints the version number.
Examples:
dirboxx -v3 -r list
dirboxx build-config
dirboxx describe-rules
dirboxx extrema o,y,l
dirboxx extrema oldest,largest /home --exclude-dir=.git
dirboxx help
dirboxx help help sub
dirboxx install
dirboxx uninstall --service=emailboxx
dirboxx version
~~~