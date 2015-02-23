### Introduction

Info on installing and removing Adobe Creative Cloud products with Munki.

### Details

Munki can install Adobe CC deployment packages generated with Adobe's Creative Cloud Packager tool. The workflow is similar to that for CS5 and CS6 applications packaged with AAMEE.

Overview:

1. Use Adobe's [Creative Cloud Packager](https://helpx.adobe.com/creative-cloud/packager.html) to package your Adobe CC product.
2. Use munkiimport to import both the CC product's Install package and the Uninstall package:

```
munkiimport /path/to/AdobeCCProduct_install.pkg --uninstallpkg /path/to/AdobeCCProduct_uninstall.pkg
```