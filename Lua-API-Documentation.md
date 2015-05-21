# Client list
The list `kass.clients` contains all clients (windows) that exist.
It is automatically managed by the C backend. The list is indexed using the window id.

***

# Window userdata
The windows are represented by a userdata type.

## Window methods

### window.move
    window:move(x, y)
    args: 
    x(int) position in horizontal direction 
    y(int) position in vertical direction 

Sets the absolute position of the window. 

### window.move_relative
    window:move_relative(x, y)
    args: 
    x(int) move amount in horizontal direction 
    y(int) move amount in vertical direction 

Sets the position relative to the current position. 

### window.resize
    window:resize(w, h)
    args:
    w(int) window width
    h(int) window height

Sets the windows width and height.

### window.show
    window:show()

Shows the window.

### window.hide
    window:hide()

Hides the window.

### window.focus
    window:focus()

Gives the window focus.

### window.raise
    window:raise()

Moves the window to the top of the window stack (show the whole window)

### window.lower
    window:lower()

Moves the window to the bottom of the window stack

## Window getcalledters

    window:getx() returns x position
    window:gety() returns y position
    window:getw() returns width
    window:geth() returns height
    window:mapped() returns true if window is mapped
    window:hasfocus() returns true if window is focused

***
# Callbacks
### kass.new_window
    kass.new_window(window)
    args: window(userdata) created window. 

Called when a new window is created.
***
### kass.setup
    kass.setup()

Called once when the wm starts, used for initialization.
***

# Input
## Binding keys
### kass.key.bind
    kass.key.bind(key, modifiers, callback)
    args: key(string), the key to bind
          modifiers(table of strings), modifiers for the binding
          callback(function), will be called when the key + modifiers is pressed

### Example
    kass.key.bind("a", {"ctrl", "mod4"} function()
        print("a was pressed with ctrl and super")
    end

