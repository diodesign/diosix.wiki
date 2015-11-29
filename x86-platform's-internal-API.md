# x86 platform's internal API 

## asm/start32.s

This assembly-level source file defines a number of functions that can be reused while bringing up the system in 32-bit mode. The video output is achieved using an 80 x 25 character text-mode display, ie: [VGA mode 3](http://wiki.osdev.org/Text_UI). The screen is mapped in at 0xb8000 in physical memory, and each character uses two bytes: the first byte defines the foreground and background color of the character, and the second byte holds the ASCII code.

Text can be written to the screen line by line via `boot_video_writeln`.

### boot_video_cls

_No parameters. No returned data. All registers preserved._

Clear the screen with a green background color and light gray foreground text color. This also resets the cursor to the top left hand corner of the display. This function should only be called during early boot up while the system is initializing.

### boot_video_writeln

_=> edx = pointer to NULL-terminated string to display_

_<= edx = pointer to end of string._
   _All other registers preserved._

Display the given string to the screen from the leftmost side of the current line position. Text will wrap around to the line below if more than 80 characters are written. After reaching the NULL terminator, a newline will be automatically inserted, meaning the next output string will start on the line below on the leftmost side.

### boot_early_error

_=> edx = pointer to NULL-terminated error message_

_Never returns._

This displays the given string on the screen, printed via `boot_video_writeln`, and then halts the system. This should be used to report a fatal error message to the user, and then prevent the kernel from continuing.
