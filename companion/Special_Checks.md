# Companion/Universal: Special Checks

Universal has some pretty funky check techniques. Here I'll unravel them!

## Version Check

Freedeck gets it's version information from `server_connected`.

## Dev Branch

Freedeck will query it's own version check and look for `-dev`.

## Debug Check

Freedeck will query `/api/dbg` and if `is` is true, then we're in debug mode. It also adds the `In (mode) Mode` which can be changed with the msg/stat property in the debug object!
