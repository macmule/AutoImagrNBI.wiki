## Prerequisites


AutoImagrNBI's goal is to automate the NBI creation process, this will do you little good if you do not have the following things in place;

### NetBoot Server Connectivity

Your mac clients need to be able to see you NetBoot server & any NBI's hosted on it. These images can be seen via the Startup Disk pref pane:

Or via Boot Picker which is accessed by holding the Option key on startup.IMG_7128

This can be tested by creating a vanilla NetBoot Image via System Image Utility, once created upload it to your NetBoot server of choice.

### OS.dmg

NBI's created with AutoImagrNBI really should be created from a clean never booted Operating System disk image (read: OS.dmg).

Clean OS.dmg's can be created via AutoDMG, Casper Admin or Composer (see "Building OS Packages" in the Casper Suite Administrator's Guide.)

Also, with AutoImagrNBI the OS versions do not have to match. 10.7+ NBI's can be created on 10.7+ Macs running AutoImagrNBI.

NOTE: Only use Composer in the case of forked builds. That is when Apple releases a "fork" of the OS for a new iteration of hardware.


### Troubleshooting the NetBoot Process

If you have any issues in setting this far, the following (despite it's age) is still the best resource to help you in "Troubleshooting the NetBoot process." Apple also has some documentation available.

Also, enabling verbose booting on a client can show where in the process things are failing & there can be issues with non-Apple Thunderbolt or USB adaptors as well as model filtering on the NBI's too.

Lastly, if you are creating NBI's in an environment where packages used in the imaging process are hosted on a JDS instance, then you will also need to create an AFP share as outlined here.
