Welcome to the Sonido wiki!

Here are some configuration presets:

1. Default
    ```TOML
    [config]
    toggle_playback = "space"
    seek_backward = "left"
    seek_forward = "right"
    seek_step = 5
    previous_track = "up"
    next_track = "down"
    quit = "q"
    show_app_title = true
    show_playlist_title = true
    show_metadata_title = true
    show_metadata_panel = true
    show_progress_title = false
    app_title_alignment = "center"
    playlist_title_alignment = "left"
    metadata_title_alignment = "left"
    progress_title_alignment = "left"
    rounded_corners = true
    accent_color = "blue"
    ```
2. Vim-like
    ```TOML
    [config]
    toggle_playback = "space"
    seek_backward = "h"
    seek_forward = "l"
    seek_step = 5
    previous_track = "k"
    next_track = "j"
    quit = "q"
    show_app_title = true
    show_playlist_title = true
    show_metadata_title = true
    show_metadata_panel = true
    show_progress_title = false
    app_title_alignment = "center"
    playlist_title_alignment = "left"
    metadata_title_alignment = "left"
    progress_title_alignment = "left"
    rounded_corners = false
    accent_color = "green"
    ```
3. Dark
    ```TOML    [config]
    toggle_playback = "space"
    seek_backward = "left"
    seek_forward = "right"
    seek_step = 5
    previous_track = "up"
    next_track = "down"
    quit = "q"
    show_app_title = true
    show_playlist_title = true
    show_metadata_title = true
    show_metadata_panel = true
    show_progress_title = false
    app_title_alignment = "center"
    playlist_title_alignment = "left"
    metadata_title_alignment = "left"
    progress_title_alignment = "left"
    rounded_corners = false
    accent_color = "black"
    ```
4. Minimalist
    ```TOML
    [config]
    toggle_playback = "space"
    seek_backward = "left"
    seek_forward = "right"
    seek_step = 5
    previous_track = "up"
    next_track = "down"
    quit = "q"
    show_app_title = false
    show_playlist_title = false
    show_metadata_title = false
    show_metadata_panel = false
    show_progress_title = false
    app_title_alignment = "center"
    playlist_title_alignment = "left"
    metadata_title_alignment = "left"
    progress_title_alignment = "left"
    rounded_corners = false
    accent_color = "white"
    ```