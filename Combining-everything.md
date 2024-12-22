# Combining everything

Knowing the syntax of the language, your file may look like this:

`test.gws`
```
global !test

0 [start]:
    set !test "Default Message"
    set $stdout "The game has begun!"
    call println
    set $scene 1
myButton [onClick]:
    set !test "Hello"
show_button [onClick]:
    set my_label !test [DynLabel]
exit_button [onClick]:
    call exit
hide_label_button [onClick]:
    set my_label hide
```

Making this script work:

To gain access to the `start`, `update` and `fixedUpdate` events, you need to go on `window.json`

`window.json`
```json
    [...],
    "default_height": 720,
    "links": [ // THIS IS WHERE TO LINK THE SCRIPTS
        "***/test.gws"
    ]
}
```

to gain access to the `onClick` you need to make it link in the GUI

`gui.json`
```json
{
"type": "BUTTON",
"text": "I guess"
"id": "myButton",
"visible": true,
"link": "***/test.gws",
"scale": [200, 20],
"position": [20, 20]
}