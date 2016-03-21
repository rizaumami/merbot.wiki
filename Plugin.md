Plugin to manage other plugins. Enable, disable or reload.

Command | Description
--------|-----------------
`!plugins` | List all plugins.
`!plugins enable [plugin_name]` | Enable `plugin_name` globally.
`!plugins enable [plugin_name] chat` | Re-enable `plugin_name` only on current chat. It won't automatically turn the `plugin_name` on, You still need to do `!plugins enable [plugin_name]` to enable `plugin_name`.
`!plugins disable [plugin_name]` | Disable `plugin_name`.
`!plugins disable [plugin_name] chat` | Disable `plugin_name` only on current chat. It won't automatically turn the `plugin_name` off, You still need to do `!plugins disable [plugin_name]` to disable `plugin_name`.
`!plugins reload` | Reload all plugins.