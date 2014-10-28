_Packaging the OS X Lion, Mountain Lion or Mavericks installer for use with Munki_

### Introduction

It is possible to package up the Mac OS X Lion or OS X Mountain Lion or Mavericks installers in order to install (or more accurately, upgrade to) Lion, Mountain Lion or Mavericks using Munki. Once you've packaged the OS X installer in this way, you may use Munki to install Lion, Mountain Lion or Mavericks in the same way you install, say, Microsoft Office.


### Details

#### Getting Started

You'll need some tools to package up the Lion, Mountain Lion or Mavericks installer.

You can download a zip archive here:

https://github.com/munki/createOSXinstallPkg/archive/master.zip

Or you may clone the Git repo:

```bash
git clone https://github.com/munki/createOSXinstallPkg.git
```
See https://github.com/munki/createOSXinstallPkg/blob/master/README.md for more info on the use of the tools.

### pkginfo notes

The receipt left behind by a `createOSXinstallPkg`-generated package may not be useful if you also want to detect that the OS has been upgraded/installed by other means.

(In other words: if you were to add an "InstallMountainLion" package to the managed_installs for a certain machine, but that machine already had Mountain Lion, installed some other way, Munki would fail to find the receipt and attempt to install Mountain Lion anyway.)

So instead we should look for receipts that will be there no matter how Lion or Mountain Lion are installed.

Here is what I've been using successfully:

**Lion:**

```xml    
<key>receipts</key>
<array>
    <dict>
        <key>packageid</key>
    	<string>com.apple.pkg.BaseSystemBinaries</string>
    	<key>version</key>
    	<string>10.7.0.1.1.1306847324</string>
    </dict>
</array>
```

**Mountain Lion:**

```xml    
<key>receipts</key>
<array>
    <dict>
        <key>packageid</key>
        <string>com.apple.pkg.BaseSystemBinaries</string>
        <key>version</key>
        <string>10.8.0.1.1.1306847324</string>
    </dict>
</array>
```

**Mavericks:**

```xml    
<key>receipts</key> 
<array>
    <dict>
        <key>packageid</key> 
        <string>com.apple.pkg.BaseSystemBinaries?</string>
        <key>version</key>
        <string>10.9.0.1.1.1306847324</string>
    </dict>
</array>
```

**Yosemite:**

```xml
<key>receipts</key>
<array>
    <dict>
        <key>packageid</key>
        <string>com.apple.pkg.BaseSystemBinaries</string>
        <key>version</key>
        <string>10.10.0.1.1.1412852630</string>
    </dict>
</array>```
