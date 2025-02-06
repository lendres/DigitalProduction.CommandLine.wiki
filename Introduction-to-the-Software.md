# Background
## Origin
The format of how command line options (or switches) should be specified to a program varies between systems and applications.  The traditional way in Unix systems is to use single letter switches that are introduced via a `-` (hyphen); e.g. `ls -l -F -a`. These types of options are commonly referred to as "flags".  Multiple flags may also be combined or grouped into one, so the example above could be rewritten as `ls -lFa`. There is also another way to specify options using the GNU "long options" which are introduced via `--` and are typically one or more whole words, e.g. `ls --long --classify --all`. 
 Arguments to long options are typically provided with `=` as in `ls --block-size=1024`.  There are also programs that use long options with single dashes, such as `mplayer -nosound`.  The GNU `--` is also used to terminate the list of options, which may be useful if you need to specify, for example, a file name that starts with a dash.

On MS-DOS options were traditionally single characters introduced via `/` a slash, e.g. `dir /w /p /a:s`.  Here the colon character serves the same purpose as `=` in the examples above.  See [Code Project Command Line Parsing](https://www.codeproject.com/Articles/19869/Powerful-and-simple-command-line-parsing-in-C#XWikipediaCLI2007) for more information on the history and traditions of command line arguments.

These days these styles are mixed heavily, and many Windows programs today also accept options prefixed with a single dash, and arguments to options, long or short, can commonly be assigned without the use of the `=` or `:` characters.  The objective was to create a library that could support all of these styles and be configurable as to which styles to allow and how they should be interpreted.

Furthermore, it is desirable to avoid clumsy code to specify which command line options were allowed and required, to retrieve and validate the supplied arguments, etc.  Another featured desired was to incorporate usage information for displaying in a help text to be automatically generated from the specifications of command line options.  An article on Code Project titled [Automatic Command Line Parsing in C#](https://www.codeproject.com/Articles/19869/Powerful-and-simple-command-line-parsing-in-C#XHayes2003) used an ingenious way to specify the available options to a program using .NET attributes.  This was a very clean, simple-to-understand way to read and manage options and parameter specifications.  However, the parser provided in that article lacked many features desired.  So Peter Palotas wrote the _Plossum.CommandLine_ parser that combined these methods with his own parser.

## Current Version
The current author and maintainer has used _Plossum.CommandLine_ for years and found it to be a powerful command line parser for .Net projects.  However, it was static and not being maintained.  The current work is an update and modernization of the library.



