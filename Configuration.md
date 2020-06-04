# Configuration
Application creates `config.ini` in `$HOME/.config/snr/`. Inside the config file is two sections which defines starting parameters and colors.

## Default:
```
[DEFAULT]
dark_mode = on/off # enters dark mode
speed_mode = on/off # enters speed reading mode
highlight = on/off # shows colored speech
double_page = on/off # enters double page view
justify_full = on/off # fully justify text
hyphenation = on/off
horizontal_padding = [0-9]+ # default: 2; If the value is greater than possible, the application will use the maximum value
vertical_padding = [0-9]+ # same here
pe_multiplier = [0.2-0.4] # perception expander line position
```
## Colors:
You can check the color values [here](https://jonasjacek.github.io/colors/). For foreground and background you can have default terminal colors by assinging `-1` value. If the terminal does not support 256 colors, the application will use basic CURSES colors.
### Default colors:
```
[COLORS]
background_light = 15
foreground_light = 0
info_light = 9
speech_light = 2
select_light = 11
speed_mode_line_light = 9

background_dark = 0
foreground_dark = 15
info_dark = 12
speech_dark = 11
select_dark = 2
speed_mode_line_dark = 12
```