# 🎮 Rich Presence
RenPy SteamLib provides functions for managing **Rich Presence**, an extended user status that is displayed by friends on Steam and shows what the player is currently doing.

# 🔧 Available Functions
Function | Description
-- | --
set_rich_presence(key, value) | Sets the key-value pair for the extended user status. This data is visible to friends on Steam.
clear_rich_presence() | Clears all key-value pairs of the extended user status.
get_persona_state() | Gets the current status of the player (for example, online, busy, offline, etc.).

> ℹ️ The keys and values must be UTF-8 encoded strings. Maximum of 20 keys per user.

# ✅ Usage Example
```renpy
init python:
    # Set the Rich Presence status
    _steamlib.friends.set_rich_presence("status", "Chapter 1: Beginning")

    # Clear the status when exiting the game
    _steamlib.friends.clear_rich_presence()

    # Get the current status of the player
    state = _steamlib.friends.get_persona_state()
    renpy.notify("Current persona state: {}".format(state))
```
