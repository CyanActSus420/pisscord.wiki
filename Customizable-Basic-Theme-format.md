_**Customizable Basic Theme format (CBT)**_ is the simplest (and as of writing this only) way to customize your pisscord experience by editing a bunch of variables inside of a single file

currently, the format supports editing just the chat screen and bg color

to use that format, edit %appdata%/pisscord/user_theme.cbt with a text editor

you can press ctrl+r to reload your pisscord client after you make any changes to the theme file instead of restarting pisscord every single time

# variable types
## Color(red, green, blue, alpha)
the Color() type is responsible for changing, well, colors
it uses decimal numberals to be used in a range of 0-1 (for example, Color(0.1, 0, 0, 1) would be a really dark red color

## Vector2(x, y)
the Vector2() type is responsible for changing stuff that uses X and Y coordinates, such as size and position
it is used by pretty much every single thing in the CBT format, so you will be seeing it a lot
uses whole numbers

# documentation
## [colors]
### bg_color | Color()
controls the background color

default: Color(0, 0.501961, 0.501961, 1)
## [chat-menu]
### chat_size | Vector2()
controls the chat box (the one where messages appear) size

default: Vector2(1264, 568)
### chat_position | Vector2()
controls the chat box position

default: Vector2(-612, -332)
### input_size | Vector2()
controls the input box (the one where you put your message in) size

default: Vector2(1184, 63)
### input_position | Vector2()
controls the input box position

default: Vector2(-612, 244)
### leave_button_size | Vector2()
controls the leave button size

default: Vector2(88, 31)
### leave_button_position | Vector2()
controls the leave button position

default: Vector2(-612, 340)
### send_size | Vector2()
controls the send button size

default: Vector2(72, 31)
### send_position | Vector2()
controls the send button position

default: Vector2(580, 276)
### clear_size | Vector2()
controls the clear button size

default: Vector2(168, 32 )
### clear_position | Vector2()
controls the clear button position

default: Vector2(484, 340)
### ping_size | Vector2()
controls the ping button size

default: Vector2(184, 31)
### ping_position | Vector2()
controls the ping button position

default: Vector2(292, 340)
### info_position | Vector2()
controls the info label (username, connected server, amount of connected users) position

default: Vector2(-612, 316)
### usrcol_position | Vector2()
controls the user color selector position

default: Vector2(484, -308)