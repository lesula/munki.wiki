As of 2.3, Munki has support for on-demand user installation/execution of certain self-service items. When an item marked as supporting "OnDemand" install is included in the list of optional_installs, an end-user can install/execute this item whenever they wish, as many times as they wish -- in other words, installing/running such an item does not cause the item to appear "installed". This can be useful to allow users to run scripts that perform maintenance tasks that normally require elevated privileges.

To illustrate the workflow around adding an OnDemand item, I'll use the case in which an customer running as a standard user does not have location services turned on, and needs to change their time zone when travelling. 
A [script](https://gist.github.com/arubdesu/346a9be9b4fad4c32ff6) can be loaded into munki with the following steps:
  
```
/usr/local/munki/makepkginfo --preinstall_script ./fix_timezone \
 --OnDemand \
 --category SelfService \
 --name change_tz \
 --pkgvers 1.0 \
 --displayname "Change Timezone" \
 --nopkg > /tmp/change_tz-1.0.plist
```
  
Then collect the [resulting file](https://gist.githubusercontent.com/arubdesu/24db242bac5708ea6daf/raw/f728089f7d8c64179d3fc51f8356c765823f793c/change_tz-1.0.plist) from `/tmp`, and place it wherever you like in a subfolder of pkgsinfo in the Munki repo. Run `/usr/local/munki/makecatalogs` to ensure it's in the catalog for clients you want to be able to access it.

Once your customer would reach their destination, (assuming the Munki service is accessible remotely,) they would see the 'Change Timezone' item in the first Software tab, along with any other optional installs. While the button still currently says 'Install' and it goes through a download process, it should apply without issue, and become available to 'Install' (meaning run) again.