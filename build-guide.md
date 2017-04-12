When creating builds, there are a few things to keep in mind.

## Build Options

For Windows builds, build 32 bit for broader compatibility, for Mac OS, build Universal builds, and for Linux, use the option to build both 64 and 32 bit versions.

## Naming Builds

All builds should be compressed into archives (generally .zip for Mac and Windows, .tar.gz for Linux). These archives should use the same naming pattern as the builds themselves, but with a -platform suffix: `pongball_YYYY-MM-DD_XXXXXXX`

For example: `pongball_2017-04-12_b01a8c5-windows.zip`

### Development Builds

Development builds should be named according to ISO date and the Git short revision that they're based on, using the pattern: `pongball_YYYY-MM-DD_XXXXXXX`

To get the short git revision, use the git rev-parse command with the --short argument. For example, to get the short revision of the current head, using the following command: `git rev-parse --short HEAD`

Here's an example build name: `pongball_2017-04-12_b01a8c5`

### Release Builds

We haven't yet decided on a release build naming scheme, but it's likely to look something like: `pongball_1.0_clever-title-here`

## Mac and Linux

For security reasons, Mac OS and Linux file systems require files to have 'executable permissions' before they can be run. These can not be easily set from Windows.

The following command will set the executable permission on the Linux binaries (adjust file name as appropriate): `chmod +x pongball_2017-04-12_b01a8c5*`

The following command will set executable permission on the Mac OS binary (adjust .app folder name as appropriate): `chmod +x pongball_2017-04-12_b01a8c5.app/Contents/MacOS/Pongball`

If these binaries have executable permissions at the time they are added to a .zip or .tar.gz archive, those permissions should be preserved when they are extracted.