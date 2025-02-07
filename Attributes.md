# Introduction
Specifying what command line options are available, the text describing them, and the properties defining exactly how they work are done through the use of attributes.  There are three attributes provided by the library, `CommandLineManagerAttribute`, the `CommandLineOptionAttribute`, and the `CommandLineOptionGroupAttribute`.

# CommandLineManagerAttribute
This attribute is applied to the class which will act as the command line manager, i.e. the class defining the command line attributes available to the program, and defining the object that will receive the values of the options specified on the command line.

## Parameters
The `CommandLineManagerAttribute` can contain the following attributes:
- `ApplicationName` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `Copyright` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `Version` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `Description` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `EnabledOptionStyles`allows you to specify the option styles that should be recognized by the parser.  It can be set to any combination of the flags from the enum `OptionStyles`.  For more information, see the [Option Styles]().
- `IsCaseSensitive` specifies whether the option names are case-sensitive or not.  The default is that options are not case-sensitive.
- `RequireExplicitAssignment` indicates whether the available assignment characters must be used for assigning a value to an option.  If this is set to false (the default), values can also be assigned to options by delimiting them from the option name with a space, e.g. `ex1.exe /name Peter`.  If set to true the example above would generate an error saying "missing value for option 'name"', since the assignment character was not specified.  Hence setting this to true requires all values to be assigned using an available assignment character, e.g. `ex1.exe /name:Peter`.  Note that this parameter is also available for option groups and options themselves, and setting it to a specific value in this attribute merely acts as the default for any options specified, and can be overridden on an individual option-by-option basis or for entire option groups if so desired.