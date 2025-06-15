Welcome to the Sonido wiki!

The config file is located at `~/.config/sonido/config.toml` and by default it contains these settings:

```TOML
[config]
toggle_playback = "space"
seek_backward = "left"
seek_forward = "right"
seek_step = 5
previous_track = "up"
next_track = "down"
remove_track = "r"
reload_config = "c"
quit = "q"
show_app_title = true
show_playlist_title = true
show_metadata_title = true
show_metadata_panel = true
show_progress_title = false
app_title_format = "┤ Sonido v{VERSION} ├"
playlist_title_format = "┤ Playlist ├"
metadata_title_format = "┤ Metadata ├"
progress_title_format = "┤ Progress ├"
app_title_alignment = "center"
playlist_title_alignment = "left"
metadata_title_alignment = "left"
progress_title_alignment = "left"
rounded_corners = true
accent_color = "blue"
```

And you can make your copy of Sonido look completely different from other ones! Adjust settings yourself or try some official config presets



Alternate config

```TOML
[config]
toggle_playback = "space"
seek_backward = "left"
seek_forward = "right"
seek_step = 5
previous_track = "up"
next_track = "down"
remove_track = "r"
reload_config = "c"
quit = "q"
show_app_title = true
show_playlist_title = true
show_metadata_title = true
show_metadata_panel = true
show_progress_title = true
app_title_format = "[ Sonido v{VERSION} ]"
playlist_title_format = "[ Playlist ]"
metadata_title_format = "[ Metadata ]"
progress_title_format = "[ Progress ]"
app_title_alignment = "right"
playlist_title_alignment = "center"
metadata_title_alignment = "center"
progress_title_alignment = "left"
rounded_corners = false
accent_color = "cyan"
```

Vim-like config

```TOML
[config]
toggle_playback = "space"
seek_backward = "h"
seek_forward = "l"
seek_step = 5
previous_track = "k"
next_track = "j"
remove_track = "d"
reload_config = "c"
quit = "q"
show_app_title = true
show_playlist_title = true
show_metadata_title = true
show_metadata_panel = true
show_progress_title = false
app_title_format = "┤ Sonido v{VERSION} ├"
playlist_title_format = "┤ Playlist ├"
metadata_title_format = "┤ Metadata ├"
progress_title_format = "┤ Progress ├"
app_title_alignment = "center"
playlist_title_alignment = "left"
metadata_title_alignment = "left"
progress_title_alignment = "left"
rounded_corners = false
accent_color = "green"
```

Minimalist config

```TOML
[config]
toggle_playback = "space"
seek_backward = "left"
seek_forward = "right"
seek_step = 5
previous_track = "up"
next_track = "down"
remove_track = "r"
reload_config = "c"
quit = "q"
show_app_title = false
show_playlist_title = false
show_metadata_title = false
show_metadata_panel = false
show_progress_title = false
app_title_format = ""
playlist_title_format = ""
metadata_title_format = ""
progress_title_format = ""
app_title_alignment = "center"
playlist_title_alignment = "left"
metadata_title_alignment = "left"
progress_title_alignment = "left"
rounded_corners = false
accent_color = "white"
```