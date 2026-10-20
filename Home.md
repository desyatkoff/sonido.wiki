Welcome to the Sonido wiki!

The config file will be automatically created on first launch and will contain these settings:

```TOML
[config]
toggle_playback = ["space"]
toggle_repeat = ["r"]
seek_backward = ["h", "left"]
seek_forward = ["l", "right"]
seek_step = 5
previous_track = ["k", "up"]
next_track = ["j", "down"]
hide_track = ["x"]
toggle_metadata_panel = ["m"]
search = ["/", "s"]
reload_config = ["c"]
quit = ["q"]
show_app_title = true
show_playlist_title = true
show_playlist_scrollbar = true
show_metadata_title = true
show_metadata_panel = true
show_progress_title = false
show_search_title = true
app_title_format = "┤ Sonido v{VERSION} ├"
playlist_title_format = "┤ Playlist │ {PLAYLIST_PROGRESS} ├"
metadata_title_format = "┤ Metadata ├"
progress_title_format = "┤ Progress ├"
search_title_format = "┤ Search ├"
app_title_alignment = "center"
playlist_title_alignment = "left"
metadata_title_alignment = "left"
progress_title_alignment = "left"
search_title_alignment = "left"
app_title_color = "blue"
playlist_color = "blue"
metadata_color = "blue"
progress_color = "blue"
search_color = "blue"
rounded_corners = true
```

For `app_title_format` setting, the placeholder `{VERSION}` will be replaced with current app version installed

For `playlist_title_format` setting, the placeholder `{PLAYLIST_PROGRESS}` will be replaced with number of current track and total tracks count (for example: `4 / 20`)

Press `reload_config` key or restart Sonido after editing to apply changes
