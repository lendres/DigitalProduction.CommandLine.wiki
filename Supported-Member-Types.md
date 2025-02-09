# Introduction
The `CommandLineOptionAttribute` can be applied to members only of the built-in types (except for object) and some types based on the built-in types.  The supported categories are:
- Built-in types.
- Nullables of built-in types.
- Arrays using built-in types.
- `System.Collections.ICollection`.
- `System.Collections.Generic.ICollection<T>`  where `T` is one of these built-in types.
- `C5.ICollection<T>` where `T` is one of these built-in types.

## Supported Built-In Types
- `bool` and `bool?`
- `byte` and `byte?`
- `sbyte` and `sbyte?`
- `char` and `char?`
- `decimal` and `decimal?`
- `double` and `double?`
- `float` and `float?`
- `int` and `int?`
- `uint` and `uint?`
- `long` and `long?`
- `ulong` and `ulong?`
- `short` and `short?`
- `ushort` and `ushort?`
- `string`
- `enum`