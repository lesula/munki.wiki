### Introduction

Building a Munki 2 Installer Package

Milestone releases of the Munki tools are made available here: https://github.com/munki/munki/releases

Automated builds of the Munki 2 installer packages are available at https://munkibuilds.org. These are not official builds, but are made available by a friendly third party.

### Building it yourself

You can also build a Munki installer package yourself.

#### Requirements

- Xcode 5, which then requires either OS X Mountain Lion or OS X Mavericks.
- git (installing Xcode 5 on Mavericks should make this available; on Mountain Lion you may need to also install the Xcode Command Line Tools)

Xcode 6 and 6.1 can instead be used (on OS X Mavericks or OS X Yosemite), but you must obtain the 10.8 SDK from an Xcode 5 application bundle and copy it into the Xcode 6.x application bundle. With an Xcode 5 DMG mounted at `/Volumes/Xcode`, you can copy it into an Xcode 6.x already installed in `/Applications`:

```sh
sudo cp -R /Volumes/Xcode/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.8.sdk /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/
```

#### Procedure

In a directory you can write to, run:

```sh
git clone https://github.com/munki/munki
```

This will create a new "munki' directory containing the latest git repo. Change into the directory:

```sh
cd munki
```

Run the build script:

```sh
./code/tools/make_munki_mpkg.sh
```

Provide your password when requested (certain steps require `sudo`).

If the script runs successfully, it will tell you where to find the Installer package:

```sh
Distribution package created at /Users/Shared/munki/munkitools-2.0.0.2088.pkg.
```