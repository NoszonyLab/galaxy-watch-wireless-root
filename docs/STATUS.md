# Status

| Item | State |
|---|---|
| SM-R870, `R870XXS2JZG3`, unlocked bootloader | works with Magisk 31.1, root in the ADB shell |
| SM-R860, `R860XXS2JZG3` | chain set in `bin/oneui8-r860/` |
| Locked bootloader | not tested |

`bin/oneui8/dirtyfrag_exploit` was built before the two-block trampoline fix in `src/dirtyfrag_exploit.c`.

## Magisk app

- On a clean system the app shows "Requires additional setup" or "Not installed". Tapping OK reboots the watch.
- After that reboot, clear the app data: root works and the dialog does not come back.
- The Install page offers only "Patch firmware / image". There is no Superuser section in Settings.
