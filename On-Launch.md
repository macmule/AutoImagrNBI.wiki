## On Launch



On Launch, AutoImagrNBI opens with  most options are greyed out, this is by design.

On selecting either, AutoImagrNBI will attempt to get their respective version details.

Once you the version details have been found, the other options will become available.

When selecting an OS.dmg for the 1st time, AutoImagrNBI may appear to "hang" This is as the OS.dmg is silently mounted using hdituil attach. The reason for this can be found in the hdiutil man page: "hdiutil attach attempts to intelligently verify images that contain checksums before attaching them. If hdiutil can write to an image it has verified, attach will store an attribute with the image so that it will not be verified again unless its timestamp changes."







With both an OS.dmg & Imagr.app selected, the rest of the main window will become available.

The NetBoot Name field will auto populate, in the format of  "<OS Version> AutoImagrNBI", the "NetBoot Image Index" will be set to a random number & the "Serve Image over" options will be shown.

If you now click "Build", & AutoImagrNBI will start the NBI creation process.

To skip to the build part of this guide, click here.