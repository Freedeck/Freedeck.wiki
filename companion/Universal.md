# Companion/Universal: Understanding `universal`

Universal is originally named Freedeck Universal. For the sake of our brains, I will just refer to it as Universal, as it is in the code.

Universal is the backbone of everything Freedeck. It's the "everything app" (ha, X) library for Freedeck. It contains many useful and required functions for my software to even operate itself!  

## Boring Part

Now I'll list every key and what it does in the Universal object.

- `screensaverStatus` (bool): Is the screensaver activated?  
- `version` (str): Version of Freedeck/Universal  
- `themes` (array): List of every theme.  
- `retrieveSession` (method): Return the raw session data from local storage  
- `createTempHWID` (method): Create a temporary HWID for the first stage of login  
- `log` (method [sender, data]): Emit the  `c2s_log` event with the data: `[Companion/${sender}] ${data}`. This gets logged to the console.  
- `save` (method [name, value]): Save the item `_sd_{name}` with the value to localstorage.
- `load` (method [name]): Grab `_sd_{name}` and return that
- `remove` (method [name]): Delete `_sd_{name}` from local storage
- `socket` (socket.io): The main socket instance for Freedeck clients
- `emit` (method [event, data]): Send over the event with it's data, while stringify'ing it if it's JSON.
- `connectionOn` (method [event, callback]): Another way to say `universal.socket.on(event, callback)`
- `setTheme` (method [t]): Set the theme to `t`
- `exportTheme` (method): Only works on companion as it looks for the `#theme-exported` element, but will export your theme
- `importTheme` (method [themeJSONData]): Import custom theme JSON/CSS rules
- `grantExperiments` (method): Enable experiments, then reload just your client
- `isInDebug`: Debug status
- `isExperimental` (method): Return true/false if experiments are on or off.
- `clearToasts` (method): Remove all toasts/notification
- `getDebuggableLogs` (method): Return a JSON object with document title, and notif log. Also has a message for those that aren't so nerdy and happen to stumble upon this.
- `sendToast` (method[message]): Add a toast with `message` to the screen
- `validSession` (method): Only called when the session is valid. Changes document title to `{owner_name}'s Freedeck` and adds a `Session valid!` toast.
- `isDevBranch` (bool): Dev branch check
- `iconCount` (num): Amount of icons on one page
- `debugStat` (str): Name of debug mode
- `root` (elem): The root element
- `hasConnected` (bool): Server connection status

Want to know more about the special checks like `isInDebug` or `isDevBranch`? [Check them out here!](Special_Checks)
