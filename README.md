assumptions:
- you are using Arch GNU/Linux
- you're trying to fix the F1 to F12 keys to work on the lofree keyboard, due to when pressed it acts like `FN+F1` is being pressed and not `F1`, when you have only pressed `F1`

______________________________________________________________________
permanent solution:
1. create a text file at `/etc/modprobe.d` say it could be `/etc/modprobe.d/hid_apple.conf`, then on that text file write
```bash
options hid_apple fnmode=2
```
3. regenerate the `mkinitcpio` via running `mkinitcpio -P` as root
4. do a reboot for the changes to take effect, now lofree keyboard F1 to F12 keys should work

______________________________________________________________________
for more info read the documentation from the Arch wiki
1. [apple keyboard from arch wiki](https://wiki.archlinux.org/title/Apple_Keyboard)
2. [mkinitcpio from arch wiki](https://wiki.archlinux.org/title/Mkinitcpio)
