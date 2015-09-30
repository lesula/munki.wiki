# Munki and Office 2016

> **NOTE:** Microsoft has had significantly issues with their release process for 2016, but have been responsive to support issues opened with them. This page may change to reflect updates in the future.

With Office 2016, Microsoft has made significant changes to how Office is packaged and deployed. The individual apps are now sandboxed and can be deployed individually. Additionally, there are now 2 ways you can purchase/license Office 2016:
 * Traditional Volume-licensed model
 * Office 365 Subscription


## Volume-licensed customers

As with Office 2011, Office 2016 is available as a traditional volume-licensed installer. This is downloadable as an ISO image from Microsoft's Volume-license portal. The volume-license installer is suitable for deployment via Munki as of version 15.13.4 without changes, otherwise you'd need to use a custom [ChoiceChangesXML](ChoiceChangesXML) to exclude the specific volume licensing package from it. Some are also excluding the Microsoft AutoUpdate installer so there isn't a first-launch prompt asking to also launch the associated daemon, since Munki will be handling those updates.

The easiest way to update Office 2016 via Munki is to use [AutoPkg](https://github.com/autopkg/autopkg) and the collection of Office 2016 recipes available in the main autopkg [recipes](https://github.com/autopkg/recipes/tree/master/MSOfficeUpdates) repo subdirectory. These recipes package and import the individual Office apps by pulling the "updates" directly from Microsoft -- the only component needed from the volume-license installer is your actual volume file (which installs as `/Library/Preferences/com.microsoft.office.licensingV2.plist`). The Office 2016 recipes are:

 * MSExcel2016.munki
 * MSWord2016.munki
 * MSPowerpoint2016.munki
 * MSOneNote2016.munki
 * MSOutlook2016.munki

In addition, you will need to deploy your volume license file to your clients either by building a pkg or using a copy_from_dmg package.

## Office 365 customers

If the Office updates (detailed above) are deployed to a system without installing the licensing file, the first Office 2016 app opened will prompt the user to log in to Office 365. Each additional app launched will prompt the end user to access the credentials in the keychain set by the first licensed app, but in any case Munki has no additional work to perform.