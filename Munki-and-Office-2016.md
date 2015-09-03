# Munki and Office 2016

> **NOTE:** This page is new and may be edited in the near future to document additional methods to install Office 2016. Office 2016 is new and certain aspects of the Volume License installer are still being investigated by the community.

With Office 2016, Microsoft has made significant changes to how Office is packaged and deployed. The individual apps are now sandboxed and can be deployed individually. Additionally, there are now 2 ways you can purchase/license Office 2016:
 * Traditional Volume-licensed model
 * Office 365 Subscription


## Volume-licensed customers

As with Office 2011, Office 2016 is available as a traditional volume-licensed installer. This is downloadable as an ISO image from Microsoft's Volume-license portal. The volume-license installer is **NOT** suitable for deployment via Munki without customization via [ChoiceChangesXML](ChoiceChangesXML).

The easiest way to deploy Office 2016 via Munki is to use [AutoPkg](https://github.com/autopkg/autopkg) and the collection of Office 2016 recipes available in the main autopkg [recipes](https://github.com/autopkg/recipes/tree/master/MSOfficeUpdates) collection. These recipes package and import the individual Office apps by pulling the "updates" directly from Microsoft -- the only component needed from the volume-license installer is your actual volume file (which installs as `/Library/Preferences/com.microsoft.office.licensingV2.plist`). The Office 2016 recipes are:

 * MSExcel2016.munki
 * MSWord2016.munki
 * MSPowerpoint2016.munki
 * MSOneNote2016.munki
 * MSOutlook2016.munki

In addition, you will need to deploy your volume license file to your clients either by building a pkg or using a copy_from_dmg package.

## Office 365 customers

If the Office updates (detailed above) are deployed to a system without installing the `/Library/Preferences/com.microsoft.office.licensingV2.plist` file, the first Office 2016 app opened will prompt the user to log in to Office 365.

(Someone who has an Office 365 subscription please provide more details)