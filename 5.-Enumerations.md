# `OptionGroupRequirement`
- `None` This is the default, and it means that no restrictions are placed on the options in this group (other than those explicitly specified for each option)
- `AtMostOne` This indicates that *at most* one of the options contained within this group must be specified. It means that either none of the options in the group, or one of the options in the group may be specified, but no more.
- `AtLeastOne` This indicates that *at least* one of the options contained within this group must be specified, i.e. one or more options from this group must be specified.
- `ExactlyOne` This indicates that *exactly* one option from this group must be specified, no more and no less.
- `All` Indicates that *all* options from this group must be specified on the command line.

# `BoolFunction`
- `Value` This makes the boolean option behave just like any other option, meaning that it expects (and requires) a value to be assigned to it on the command line. The value must be one of Bool.TrueString or Bool.FalseString disregarding case.
- `TrueIfPresent` his is the default behavior for boolean options. It means that the option does not accept a value on the command line. Instead, if the option is present on the command line, the value of the member to which the attribute defining the option is applied will be set to the value true. As usual the value of the member will not be set at all by the CommandLineParser if the option is not specified on the command line.
- `FalseIfPresent` his makes the option behave the same way as if TrueIfPresent was specified, with the difference that it sets the value of the member to which the attribute was applied to false if the option is specified on the command line.
- `UsePrefix` This flag is only valid if the `EnabledOptionStyles` attribute includes `OptionStyles.Plus`.  It means that the option does not accept a value, but instead, the character introducing the option (the prefix) will determine what value the option will get.  If the option is specified with a minus (`-`), the option is set to false and if the option is specified with a plus (`+`) the option is set to true.