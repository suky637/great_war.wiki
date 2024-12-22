# Syntax

The syntax is pretty easy

## Creating functions

To create functions, use the following:

`id [event]:`
- The `id` is from *what* will the event get called by, it can be a scene or a GUI component.
- the `event` is the type of event that will get called. As of 22th December 2024, there are those 4: `onClick`, `start`, `update` and `fixedUpdate`

Example:

`Play [onClick]:`

## Interpreter variables

Those variables are stored in the interpreter, and they are used for a specific matter.

Here's all the interpreter's variable (they are defined with the '`$`' prefix):
- `$stdout` this one serves only for printing text in the terminal
- `$scene` this one serves to change scene that is rendered

### Setting those variables

To set those variables, you can simply use the `set` keyword.

Here's an example:

`set $scene 1`

this one changes the scene to the 2nd scene (index starts with 0)

## Global variables

Those variables can be used across files, anytime, but they need to be defined first.

Here's how to create one
`global !name`

**DO NOT FORGET THE '!' PREFIX**

you can set them using the `set` like global variables

## Calling pre-defined functions

You can call pre-defined functions by doing `call <function name>`

At the moment we currently only support those functions:
- `print`: prints the string
- `println`: prints the string then add an EOL character
- `exit`: closes the program

## Changing values of GUI elements

Currently we only support modifying the `DynLabel` GUI element.

here's how to do it:

`set gui_element_id "new text (can be a global variable also)" [DynLabel]`

## Hiding / Showing GUI elements

To show / hide elements, you can simply do that:

`set gui_element_id show` or `set gui_element_id hide`

## Math

Currently there isn't much math support, but we still support some basic stuff

You can add by doing this:

`add !global_variable 10` or `add !global_variable !global_variable_2`

or doing that:

`mul !global_variable 10` or `mul !global_variable !global_variable_2`

**floating point is supported.**