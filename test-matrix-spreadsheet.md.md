|||||||||
|--- |--- |--- |--- |--- |--- |--- |--- |
|Machine Name|accton-asgvolt64|accton-wedge100bf-32x|accton-wedge100bf-65x|qemu-x86_64|delta-tn48m|stordis-bf2556x-1t|stordis-bf6064x-t|
|||||||||
|Builds via mc_build||||||||
|Installs via ONIE||||||||
|Boots via ONIE||||||||
|Boots with no Errors (dmesg)||||||||
|systemctl list-units --failed||||||||
|power cycles with no errors||||||||
|Ptest-runner builds and installs||||||||
|ptest run||||||||
|Check for ONLP errors in the boot sequence with `dmesg`||||||||
|Run `onlps` and/or `onlpdump` and verify that the output is correct (per machine)||||||||
|Run `onlps chassis onie show`||||||||
|Run `onlps chassis asset show`||||||||
|Run `onlps chassis env`||||||||
|Run `onlps sfp inventory`||||||||
|Run `onlps sfp bitmaps`||||||||
|Run `onlps sfp dev read <port> <devaddr> <addr> <len>` eg onlps sfp dev read 49 0x50 0 256||||||||
|Run `onlps platform manager run 30`||||||||
|Run `onlps fan percentage get 1; sleep 5; onlps fan percentage set 1 100` You will want to reset the fan speed with the got percentage in the first part of the command||||||||
|Run `onlps oid to json psu-1 debug-all`||||||||
|Run `onlps chassis debug show`||||||||
|Verify Stratum is running.||||||||
