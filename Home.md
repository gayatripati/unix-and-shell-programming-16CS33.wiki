Welcome to the unix-and-shell-programming-16CS33 wiki!
Security-Enhanced Linux secures the dmesg processes via flexible mandatory access control.

**The dmesg processes execute with the dmesg_t SELinux type. You can check if you have these processes running by executing the ps command with the -Z qualifier.

1) -D –console-off : disable the messages printing to console.
2) -E –console-on : Enable printing messages to console.
3) -F –file file : read the messages from given file.
4) -d, --show-delta

Display the timestamp and time delta spent between messages. If used with --notime then only the time delta without the timestamp is printed.