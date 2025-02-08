# Introduction
Specifying what command line options are available, the text describing them, and the properties defining exactly how they work are done through the use of attributes.  There are three attributes provided by the library, `CommandLineManagerAttribute`, the `CommandLineOptionAttribute`, and the `CommandLineOptionGroupAttribute`.

# CommandLineManagerAttribute
## Usage
Applied to the class.

## Description
This attribute defines the class as the command line manager.

## Parameters
The `CommandLineManagerAttribute` can contain the following attributes:
- `ApplicationName` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `Copyright` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `Version` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `Description` descriptive property that defaults to the corresponding attribute defined on the executing assembly.
- `EnabledOptionStyles`allows you to specify the option styles that should be recognized by the parser.  It can be set to any combination of the flags from the enum [`OptionStyles`]().
- `IsCaseSensitive` specifies whether the option names are case-sensitive or not.  The default is that options are not case-sensitive.
- `RequireExplicitAssignment` indicates whether the available assignment characters must be used for assigning a value to an option.  If this is set to false (the default), values can also be assigned to options by delimiting them from the option name with a space, e.g. `ex1.exe /name Peter`.  If set to true the example above would generate an error saying "missing value for option 'name"', since the assignment character was not specified.  Hence setting this to true requires all values to be assigned using an available assignment character, e.g. `ex1.exe /name:Peter`.  Note that this parameter is also available for option groups and options themselves.  The priority order is option, group, class.  That is setting it at the option level overrides everything else and setting it at the group level overrides the class level.

# CommandLineOptionGroupAttribute
## Usage
Applied to the class.

## Description
An option group is a logical grouping of options. This serves mainly two purposes. One purpose is to group the options into groups containing functionally similar options, since when the usage text is retrieved from the command line parser the options are also grouped according to the grouping specified.

## Parameters
- `Id` identifier that must be unique among the option groups.  It is used to group parameters.  The `CommandLineOptionAttribute` uses this value to specify which group it belongs to.
- `Name` a user friendly name for the group.
- `Description` a description of the group.
- `Require` specifies how many of the options in the group can be used.  The value is from the enumeration [`OptionGroupRequirement`](https://github.com/lendres/DigitalProduction.CommandLine/wiki/Enumerations#OptionGroupRequirement)
- `RequireExplicitAssignment` The group-level version of [`CommandLineManagerAttribute RequireExplicitAssignment`](#parameters)




# CommandLineOptionAttribute
## Usage
Applied to the parameters.

## Description
Defines parameters that are command line options.  These parameters will be set by the command line manager if the associated command line arguments are provided to the application.

## Parameters
- `Name` This denotes the name of the option as it should be specified on the command line.  If this property is not explicitly specified, the name of the option will be the same as the name of the member to which the attribute is applied.
- `` 
- `` 
- `` 
- `` 
- `` 
- `` 
- `` 
- `` 
- `` 
- `RequireExplicitAssignment` The option-level version of [`CommandLineManagerAttribute RequireExplicitAssignment`](#parameters)
