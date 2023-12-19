# Develop/API: Web | Endpoints

Freedeck communicates with itself through a web server.  
Thus, it has exposed endpoints (that are not harmful!)

## Endpoints | GET

- `/api/dbg` - Get the current "debug" status. Returns a JSON object (in debug mode) `{status: true, msg: "Debug"}`.  

  - `status` is used for `universal.isInDebug`  
  - `msg` is used for `universal.debugStat` in the `in (mode) Mode` message.  

- `/api/endpoints` - Get all the current web endpoints and socket events. Returns a JSON object `{api: [], sock: []}`

- `/api/theme` - Get the current theme. Returns a JSON object (with Default theme enabled) `{theme: "Default"}`

## Endpoints | POST

- `/api/upload/icon` - Upload an icon, returns a JSON object `{oldName: "", newName: ""}`

- `/api/upload/sound` - Upload a sound, returns a JSON object `{oldName: "", newName: ""}`
