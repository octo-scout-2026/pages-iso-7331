---
layout: default
---
# iso probe

Control fixture for GitHub Pages build isolation. The symlink `leak-passwd.txt` points at
/etc/passwd and is excluded by the safe-mode build. See build logs for the config-dir and
include-name traversal refusals.
