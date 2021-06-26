Bot Configuration
=================

`botconf.json` stores the configuration data for 8bot. It supports the following fields:

- `command_prefix: List<String>` - A list of prefixes the bot understands. Example: `['vote!', 'Vote!']`
- `test_mode: Bool`: Enables some debugging features, like using non-minified scripts.
- `admins: List<Int>`: A list of Discord User IDs for people with admin permissions.
- `default_ttl: Int`: Time in minutes until keys are invalidated.
- `postentries_channel: Int`: Discord Channel ID for the channel that the `postentries` command drops its data to.
- `notify_admins_channel: Int`: Discord Channel ID for the channel admin notifications are sent to.
- `bot_key: String`: Discord Bot authorization key.
- `url_prefix: String`: Base public URL for the bot. It is displayed in info commands. `http://127.0.0.1:8251` is handy for testing.
- `http_port: Int`: Port the HTTP server listens on.
- `allowed_hosts: List<String>`: If a user submits an MP3 link that doesn't start with a string listed in this list, it is rejected.