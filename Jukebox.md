# GoodWatch as a Touch Tunes Remote

The Jukebox applet is a remote control implemented by NotPike for
second and later generation Touch Tunes jukeboxes as a port of
[The-Fonz](https://github.com/notpike/The-Fonz) script for the Yard
Stick One.

On pressing Set, you will be asked for an 8-bit pin number in decimal.
(`000` seems to work at most bars.)  After entering the number, the
following buttons become available.  For example, hitting zero will
skip the current song.

```
  ____________________
 / ,---------------.  \
 | |    JUKEBOX    |  |
 | `---------------'  |
 | [7]  [8]  [9]  [%] |
 | power ^  editQ     |
 | [4]  [5]  [6]  [X] |
 | <--  O K  -->      |
 | [1]  [2]  [3]  [-] |
 | pause v  saveQ     |
 | [0]  [.]  [=]  [+] |
 \_skip_______________/  
```


After exiting the Jukebox into the Clock application, the fallthrough
row sends popular commands.  `1` is Pause, `3` is Power, and `-` is
Skip.  `2` is not yet used.