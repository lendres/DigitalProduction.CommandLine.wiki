# Introduction
This repository contains several examples of how to use the library in your applications.

If you are just getting started with the library, it is recommended to start with the first two items listed in the _Descriptions_ of the _Unit Tests_ below.  Use the Wiki for reference about any components.

Once the basic construction of a command line argument setup is understood, it is recommended to move on to the _Demo_ to see an example in a full application.  This should be sufficient information to get a basic example working.

More advanced or specific techniques are contained in the other _Unit Tests_ which can be examined on an as-needed basis.

# Unit Tests
## Introduction
The unit tests come in file pairs, one file that contains one or more `CommandLineManager`s and one file that contains tests for the managers.  The tests are in a file with the same name as the managers, but using the prefix `Test`.  For example, the file `Arguments1.cs` is tested by the file `TestArguments1.cs`.

## Descriptions
- `Arguments1.cs` is a basic example of how to set up a class to work with the command line parser.
- `Arguments2.cs` is a more complex example that shows how to use option groups.
- `NullableManagers.cs` contains examples of using all the possible data types and their nullable versions.
- `MiscellaneousManagers.cs` contains tests for different types and styles of inputs.

# Demo
This project demonstrates one possible method for using the command line parser in a .Net Maui application.  The command line parser is set up as a service and parsing is done on the construction of the view model.

If you are not familiar with .Net Maui or MVVM application, a complete reading of the demo could be difficult.  However, it is not strictly necessary.  The real work is done in the `CommandLineService` class. The rest is related to creating the GUI.  Note that `CommandLineService.ParseCommandLine()` must be called before attempting to access any of the command line arguments.