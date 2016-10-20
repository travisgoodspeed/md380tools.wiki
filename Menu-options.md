# Date Format

Allows selection of different formats of the date line in idle screen. "Alt. format" shows the last destination id used in voice packets. "!" shows it was silent, not on speaker because id was not in rxlist

# Promisc

Allows listening to voice calls not in the rxlist.

# Experimental

Enables unstable, and otherwise unfinished features. This setting is reset every time the handset is turned on.

# USB logging (was: Debug)

Enables output on the USB port. Consumes extra CPU power and thus battery charge.

Also enables system parts, that only produce output on the USB port.

# Netmon / DevOnly!!

Enables console style information screens, with internals from the handset. Controllable via hotkeys.

Currently:
* 5 clear syslog
* 6 send syslog to USB (if debug enabled)
* 7 show normal screen 
* 8 show screen 1
* 9 show screen 2
* # show screen 3

Not the same on every release.

Netmon screen 3 shows a list of radiopackets decoded:
* cs G 2046058->204 (= start of group call from 2046058 to 204)
* ce G 2046058->204 (= end of group call from 2046058 to 204)
* dh U 2043042->5057 (= datamessage from 2043042 to user 5057, which is the APRS gateway)
