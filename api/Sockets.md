# Develop/API: Client | Sockets

Freedeck communicates with the host through socket.io.

Events are notated like this:  
`event_name` (Arg1Type Name, Arg2Type Name, etc) - Usage - Type (if applicable!)

## Events | C2S

- `c2s_log` (String a) - Log `a` to the console
- `c2sd_login` (String password) - Check your password against the set one, then either validate or invalidate session! - `data`
- `c2sr_login` (String temp_hwid) - Send temporary HWID to the server, asking if can login. - `request`
- `c2sr_login_cont` (String temp_hwid) - Send HWID to server again to let it know this socket is allowed to login. - `request`

## Events | S2C

- `keypress` ({name, icon?, path?, keys?, uuid}) - This is where the Freedeck magic happens. This takes in direct sound data and checks if it exists. If so, press that button!

- `server_connected` (Boolean useauth, String version) - Tell client if authentication is used, and tell it our server version
- `set-theme` (String themename) - Set the client's theme. Not using server-side themes (Custom only), anything client-side will be set.

- `s2cs_login` (String sessionID, String redirect) - The client has successfully authenticated, thus it saves sessionID, and will redirect itself to `redirect`.
- `s2ca_login` (String redirect, String login_message, String name)
- `s2ca_incorrect_pass` - Tells client the password is wrong.

- `user_ack_cont` - Client is allowed to continue with login process.
- `user_ack_cont` (String session_expired) - Session expired, due to server restart or just plain expiration.

- `session_valid` - Tells client it can proceed, it's auth'd.
- `session_invalid` - Tells client session is invalid.

### Events | Companion

- `c-change` - Tell every Freedeck socket to reload itself.
- `c-connected` - Tell Freedeck host this socket is Companion. Potentially unsafe, haven't truly tested.
- `c-delete-key` ({name: ""}) - Delete key by *name* finding. This should be UUID now.
- `c-del-theme` - Remove user's custom theme
- `c-info-change` ({ type: 'key_edit', uuid, oldIcon, icon, key, keysArr, ogValues, oldpath, newpath, newname, name }) - Edit button info
- `c-info-change` ({ type: 'screenSaver_soc', screenSaverActivationTime }) - Edit screensaver activation time
- `c-newkey` ({name, uuid, path?, keys?}) - Create a new button (Requires a path or keys attribute! This determines the type of button)
- `c-reset` - Reset all of your settings across all clients
- `c-send-theme` (String themedata) - Relay `themedata` to all Freedeck clients
- `c-theme` (String newtheme) - Set your theme to `newtheme`
