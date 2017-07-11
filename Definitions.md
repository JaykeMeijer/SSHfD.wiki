Definitions are used to describe functionality sets for a device. For example, a definition can add a number of sets of functions related to the OS of the device. Another example is a definition that adds Git functions to a device.

A number of default definitions are provided with the program. It is also possible to create your own definition, to support more specific devices.

# Creating definitions

A definition is a `json` file located in `[root]/definitions` and must have the following structure:
```
{
    "name": <Name of the definition, this must be unique>,
    "description": <Description of this definition>,
    "functions": <An object describing the function sets added by this definition>
}
```

The functions object looks as follows:
```
{
    <function set name>: [
        <function object>,
        <another function object>
    ],
    <function set name>: [
        <function object>,
        <another function object>
    ]
}
```

If a function set name is used if several definitions, these will be merged into one function set.

The function object describes a specific [function](https://github.com/JaykeMeijer/SSHfD/wiki/Functions). See the Wiki page for function on the different types of functions.