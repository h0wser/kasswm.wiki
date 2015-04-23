## Client list
The list `kass.clients` contains all clients (windows) that exist.
It is automatically managed by the C backend. The list is indexed using the window id.
The clients have data about a window like x and y, these values are just data, they aren't linked to the actual physical window (yet).

## Callbacks
### kass.new_window
    kass.new_window(window)
    args: window = {id, x, y, w, h, mapped} 

Called when a new window is created.
***
### kass.setup
    kass.setup()

Called once when the wm starts, used for initialization.
***
