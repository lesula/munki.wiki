### Introduction

Building a Munki 2 Installer Package

Milestone releases of the Munki tools are made available here: https://github.com/munki/munki/releases

Automated builds of the Munki 2 installer packages are available at https://munkibuilds.org. These are not official builds, but are made available by a friendly third party.

### Building it yourself

You can also build a Munki installer package yourself.

#### Requirements

- Xcode 7, which requires either Yosemite or El Capitan depending on the version.
- git (which you get for "free" when you install Xcode...)

#### Procedure

In a directory you can write to, run:

```sh
git clone https://github.com/munki/munki
```

This will create a new "munki" directory containing the latest git repo. Change into the directory:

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
Distribution package created at /Users/Shared/munki/munkitools-2.8.1.2835.pkg.
```