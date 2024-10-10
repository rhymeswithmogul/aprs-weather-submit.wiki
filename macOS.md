# `aprs-weather-submit` on macOS
It just works.

## System Requirements
You will need a Mac running any version of macOS (also known as OS X and Mac OS X).  The binary is compiled for PowerPC, Intel, and Apple Silicon, so it should run on pretty much any Mac ever made -- even the PowerPC 603 (XPostFacto users rejoice!).

The app, installer, and disk image are signed but not notarized.  You may need to Control-click/right-click the disk image and/or the installer, and choose Open, to bypass Gatekeeper.  This is normal.  See the Roadmap below for my complaints.

## Compilation
While there is no build script for macOS included, you can use the command-line `gcc` or `clang` tools to build this app.

For complete instructions, see the Release Build page.

## Roadmap
There are some minor issues.

### Notarizing the App
My code is signed, but it's not notarized, so recent versions of macOS will warn you or stop you when opening the installer.  Control-click/right-click the installer and choose Open to get past it.

A code signing certificate was expensive enough!  I'm not paying another $99/year just to notarize this app.  If you're willing to do it for me, though, reach out!

### Untested support for early versions of macOS
I had to compile my PowerPC binaries to support macOS 10.4 "Tiger".  I wasn't able to link with the 10.2 or 10.3 SDKs without getting a lot of missing `ppc64` symbols.  If you have a Mac running macOS 10.3 or older, and you have Xcode or Project Builder installed, hit me up and we'll do some testing.

### No support for iOS
I don't believe iOS supports `stdio.h`, so this may never work on iOS.  Without a terminal, it'd be pretty useless anyway.  However, if you can figure out an easy way to make this work (it'd be acceptable if it were only for jailbroken phones), feel free to submit a pull request!  That being said, I could see someone using my code as a library, to create APRS packets for another app to use.

### Not tested on ARM64e
macOS 11 introduced the `arm64e` architecture.  This is some memory-safer variant of `arm64`.  As of macOS 13 "Ventura", only `arm64e` binaries signed by Apple would run, with all others being killed.  This is because the <abbr title="Application Binary Interface">ABI</abbr> was not yet stable.  I don't know if that's changed in the latest macOS, but just in case, my app includes an ARM64e build.  If someone could test it on Apple Silicon, that'd be great.

### Not optimized for other architectures, but that's okay.
The version of GCC I used on macOS Tiger supports other architecture variants such as `ppc603e`, `ppc604e`, `ppc7400` (G4), `ppc7450` (G4e), `ppc970` (G5, 32-bit code); and sometime around macOS 10.8, `x86_64h` (Haswell) showed up.  However, the compiled code was functionally identical, even when forcing things like AltiVec and SSE4.2, so *my* binary doesn't include those sub-architectures.  If you're compiling this code for your system, feel free to use one of these.  I can't promise it'll be faster, but it will compile and run.