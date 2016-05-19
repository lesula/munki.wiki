### Deploying GarageBand with Munki
Deploying GarageBand itself is pretty straightforward however the Apple Loops element can cause issues if not done correctly.  

#### Import GarageBand
GarageBand 10 is now a App Store application, please follow the guidelines for the importing GarageBand from the [[ App Store Apps | App-Store-Apps ]] page.

#### Import Apple Loops
In most settings, you will want to deploy at least the CoreContent Apple Loops so users are not prompted to install themselves on first launch. If you decide to skip installing these CoreContent loops, GarageBand will download them on first launch. Followed by prompting an administrator for their authorization to start the installation of these packages.

1. Download the latest loops. [@cwindus](https://github.com/cwindus/) currently hosts a script that will download the latest loops for you located: [garageband](https://github.com/cwindus/garageband). Please see the repo Readme for more information.

    ```bash
    $ ./get_audio_content.py -p garageband -y 2015 2016 -o ~/Downloads/GBContent
    ```

1. Now you will want to use munkiimport on the packages that you wish to deploy.

    Requirements (for silent install):
    ```txt
    MAContent10_GarageBandCoreContent_v3.pkg
    MAContent10_GarageBandCoreContent2.pkg
    ```

    Optional:
    ```txt
    MAContent10_GarageBandPremiumContent.pkg
    MAContent10_GB_StereoDrumKitsSongWriter.pkg
    MAContent10_GB_StereoDrumKitsAlternative.pkg
    MAContent10_GB_StereoDrumKitsRock.pkg
    MAContent10_GB_StereoDrumKitsRnB.pkg
    MGBContentCompatibility.pkg
    ```

1. The above CoreContent packages contain the same package identifier as such munki will, by default, only attempt to install the latest version (V3) however GarageBand 10.1.0 requires both. You will need to modify your pkginfo for the `MAContent10_GarageBandCoreContent_v3.pkg` package to require `MAContent10_GarageBandCoreContent2.pkg`. Sample snippets below:


    MAContent10_GarageBandCoreContent-2.0.0.0.1.1256150330.plist
    ```xml
    	<key>update_for</key>
    	<array>
    		<string>GarageBand</string>
    	</array>
    	<key>version</key>
    	<string>2.0.0.0.1.1256150330</string>
    ```

    MAContent10_GarageBandCoreContent-3.0.0.0.1.1256150330.plist
    ```xml
    	<key>requires</key>
    	<array>
    		<string>MAContent10_GarageBandCoreContent-2.0.0.0.1.1256150330</string>
    	</array>
    	<key>update_for</key>
    	<array>
    		<string>GarageBand</string>
    	</array>
    	<key>version</key>
    	<string>3.0.0.0.1.1256150330</string>
    ```

1. All other optional Apple Loops packages can be set placed in your manifests `optional_installs` array or set as an `update_for` if you wish for them to be deployed as well.


Resource: [Download all of the GarageBand content loops](http://www.amsys.co.uk/2015/02/download-garageband-logic-pro-x-content-loops-deployment/)