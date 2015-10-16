### Introduction

Munki can be configured to install available Apple Software Updates, with the benefit that users don't need to be administrators to install updates.


### Details

To install Apple Software Updates with Munki, set InstallAppleSoftwareUpdates to True in [[/Library/Preferences/ManagedInstalls.plist|Preferences]]:

```xml
<key>InstallAppleSoftwareUpdates</key>
<true/>
```

Or using defaults:

```bash
defaults write /Library/Preferences/ManagedInstalls InstallAppleSoftwareUpdates -bool True
```

You may also direct Munki to use a different Apple Software Update server (for example, one you host internally) by setting the SoftwareUpdateServerURL key in /Library/Preferences/ManagedInstalls.plist to the appropriate CatalogURL:

```xml
<key>SoftwareUpdateServerURL</key>
<string>http://applesus.myorg.org:8088/index-leopard-snowleopard.merged-1.sucatalog</string>
```

or again with the defaults command:

```bash
defaults write /Library/Preferences/ManagedInstalls SoftwareUpdateServerURL "http://applesus.myorg.org:8088/index-leopard-snowleopard.merged-1.sucatalog"
```

(Setting this value is not currently recommended under OS X 10.11 El Capitan)

#### Apple update behavior notes

Munki updates and Apple Software updates can appear and be installed in the same Munki session. To prevent possible conflicts, if any item to be installed or removed from the Munki server is an Apple item, Apple updates will not be processed in the same session. An item from the Munki server is identified as an Apple item if it has a pkg receipt identifier starting with "com.apple" or if the pkginfo for the item has an "apple_item" key set to true.

#### Mavericks+ notes

Due to changes in how the `/usr/sbin/softwareupdate` tool works starting with OS X 10.9, you may have unexpected/undesirable results if you use MCX or configuration profiles to manage the `CatalogURL` in `com.apple.SoftwareUpdate`. See this discussion: https://groups.google.com/d/topic/munki-dev/fxnOkoweSIo/discussion

As an alternative to managing this preference with MCX or configuration profiles, consider just directly setting your desired `CatalogURL` in `/Library/Preferences/com.apple.SoftwareUpdate.plist`.

#### El Capitan notes

Due to changes in how the `/usr/sbin/softwareupdate` tool works starting with OS X 10.11, it is no longer recommended to set SoftwareUpdateServerURL in Munki's preferences. Instead you should just allow Munki to use whatever Apple Software Update is using "normally" -- either the system defaults, or a CatalogURL value set in the com.apple.SoftwareUpdate preferences domain.

#### Apple Update Metadata

Munki supports admin-provided additional metadata for Apple updates, which allows admins to better control the timing and conditions of Apple updates.  **Adding metadata information for an Apple update cannot cause Munki to offer any update Apple Software Update will not offer.** It can only change *how* the update, if available from Apple Software Update, is installed. It can allow Munki to install an Apple update in an unattended manner; it can require a logout or restart even if the update normally would not require these, or it can be force installed after a certain date. Again, if Software Update is not offering the item to the client, Apple Update Metadata cannot force it to do so.

More info on Apple Update Metadata is [[Pkginfo For Apple Software Updates|Pkginfo-For-Apple-Software-Updates]].


#### Using the Munki tools only to install Apple Software Updates

You can use the Munki tools without any Munki repository to install Apple updates. In /Library/Preferences/ManagedPreferences.plist, set `AppleSoftwareUpdatesOnly` to True. 

```bash
defaults write /Library/Preferences/ManagedInstalls AppleSoftwareUpdatesOnly -bool True
```

managedsoftwareupdate will then not request a manifest and catalog(s) from a Munki server, but will proceed directly to checking for (and possibly installing) Apple Software Updates.

Apple Update Metadata functionality is not available with this configuration, since the additional metadata is stored in a Munki repo.