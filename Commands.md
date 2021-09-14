[![cmd](https://badges.fyi/static/go.dev/Documentation/29BEB0)](https://pkg.go.dev/github.com/df-mc/dragonfly/dragonfly/cmd)

## Overview

Package cmd implements a Minecraft specific command system, which may be used simply by 'plugging' it in and sending commands registered in an AvailableCommandsPacket.

The cmd package handles commands in a specific way: It requires a struct to be passed to the cmd.New() function, which implements the Runnable interface. For every exported field in the struct, executing the command will result in the parsing of the arguments using the types of the fields of the struct, in the order that they appear in.

A Runnable may have exported fields only of the following types: int8, int16, int32, int64, int, uint8, uint16, uint32, uint64, uint, float32, float64, string, bool, mgl64.Vec3, Varargs, []Target or a type that implements the cmd.Parameter, cmd.Enum or cmd.SubCommand interface. Fields in the Runnable struct may have the `optional:""` struct tag to mark them as an optional parameter, the `suffix:"$suffix"` struct tag to add a suffix to the parameter in the usage, and the `name:"name"` tag to specify a name different than the field name for the parameter.

Commands may be registered using the cmd.Register() method. By itself, this method will not ensure that the client will be able to use the command: The user of the cmd package must handle commands itself and run the appropriate one using the cmd.ByAlias function.

## Creating a command

Creating a command requires you to create a structure that implements the [cmd.Runnable](https://pkg.go.dev/github.com/df-mc/dragonfly/dragonfly/cmd#Runnable) interface.

Example `cmd.Runnable` implementation:

```go
// ExampleCommand contains our command parameters.
type ExampleCommand struct {
    // Each parameters requires the field to be exported in order for the command to work properly.
    // By default, dragonfly requires the field to not be nil or it will not run the command.
    Number int
}

// Run will be called when the player runs the command. In this case, we will print the number back to the player
func (c ExampleCommand) Run(source cmd.Source, output *cmd.Output) {
    output.Printf("%d", c.Number)
}

```