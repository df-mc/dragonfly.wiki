[![cmd](https://badges.fyi/static/go.dev/Documentation/29BEB0)](https://pkg.go.dev/github.com/df-mc/dragonfly/dragonfly/cmd)

## Index
* [Overview](#overview)
* [Creating a command](#creating-a-command)
* [Sub commands](#sub-commands)
* [Registering commands](#registering-commands)
* [Other resources](#other-resources)

## Overview

Commands are a very important part of Minecraft and dragonfly allows developers to use this API to extend the Minecraft command system. A command requires to implement the cmd.Runnable interface where the structure can be registered with the `cmd.Register` function

## Creating a command

Creating a command requires you to create a structure that implements the [cmd.Runnable](https://pkg.go.dev/github.com/df-mc/dragonfly/dragonfly/cmd#Runnable) interface.

Example `cmd.Runnable` implementation:

```go
package commands

import "github.com/df-mc/dragonfly/server/cmd"

// ExampleCommand contains our command parameters.
type ExampleCommand struct {
    // Each parameters requires the field to be exported in order for the command to work properly.
    // The `cmd:""` struct tag may be specified to change the name of the parameter and its suffix.
    // Supported type: int*, uint*, float*, string, bool, mgl64.Vec3, []cmd.Target, cmd.Enum ...
    Number int `cmd:"number"`
    // This would not require the user to specify this field
    OptionalMessage cmd.Optional[string]
}

// Run will be called when the player runs the command. In this case, we will print the number back to the player
func (c ExampleCommand) Run(source cmd.Source, output *cmd.Output) {
    output.Printf("%d %s", c.Number, c.OptionalMessage)
}

```

## Sub commands

## Registering commands

Registering commands can be done via `cmd.Register`.
An example implementation of `cmd.Register` for simple commands:
```go
package main

import "github.com/df-mc/dragonfly/server/cmd"

func registerCommands() {
    cmd.Register(cmd.New("example", "An example of using commands", []string{"eg"}, commands.ExampleCommand{}))
}
```

## Other resources
* [df-mc/plots](https://github.com/df-mc/plots/tree/master/plot/command)