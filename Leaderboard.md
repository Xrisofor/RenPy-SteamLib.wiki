# 🏆 Leaderboards
RenPy SteamLib provides a set of wrapper functions to work with **Steam Leaderboards** via `SteamUserStats`. These functions allow you to create, access, and update leaderboard data in your game.

# 🔧 Available Functions

Function | Description
-- | --
find_leaderboard(name) | Finds an existing leaderboard by its name. Returns a leaderboard object or `None` if not found.
find_or_create_leaderboard(name) | Finds a leaderboard by name, or creates it if it doesn't exist. Returns the leaderboard object.
get_leaderboard_entry_count(leaderboard) | Returns the total number of entries (positions) on the specified leaderboard.
get_leaderboard_name(leaderboard) | Returns the string name of the specified leaderboard.
upload_leaderboard_score(leaderboard, score) | Uploads the current user's score to the leaderboard. Only the best score will be kept (Steam default).

> ℹ️ All functions require you to first retrieve or create a leaderboard object via `find_leaderboard` or `find_or_create_leaderboard`.

# ✅ Usage Example
```renpy
init python:
    # Try to find or create a leaderboard
    leaderboard = _steamlib.user_stats.find_or_create_leaderboard("Chapter1Score")

    # Upload a score (e.g. 2500 points)
    if leaderboard:
        result = _steamlib.user_stats.upload_leaderboard_score(leaderboard, 2500)
        if result and result.m_bSuccess:
            renpy.notify("Score uploaded to leaderboard!")
```
