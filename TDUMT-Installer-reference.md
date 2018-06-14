This article only applies to TDU 'Mod And Play' installers, which have been used by many mods since 2009.

# Files and folders layout
Mod installer comes onto HDD this way ([d] stands as directory, [f] as file):

* **[d] patchs**: instructions and installed files (or packed files)
* **[d] xml**: reference resources required by application
* **[f] ........exe**: installer program
* **[f] DjeFramework1.dll**: required by application
* **[f] image.png**: 640x360 picture used as installer background
* **[f] ModAndPlayDebug.log**: events occured during previous install
* **[f] patch.log**: events occured during previous install (detailed)
* **[f] TduModdingLibrary.dll**: required by application

## Contents of patchs directory

* **[f] install.pch**: install instructions
* **[f] uninstall.pch**: uninstall instructions (optional)
* Other files to be used in install/uninstall process, in the layout you like... provided they correctly match with the paths given in instructions.

## Files and packed files

Two file types are supported:

* Regular files, which will replace an entire file in TDU directory
* Packed files, which will replace a file into a TDU bank (.BNK) file without altering other files in the bank.

# (un)install.pch file reference

## Install

Here is a sample install.pch file: https://gist.github.com/djey47/0a6972415e33de3a4022d5cbdcc51b74

### Sections

**properties**

Expresses all information required by the installer software:
* Mod name, description and version
* REF of replaced vehicle
* credits (roles)
* dependencies and exclusions between install groups.

**instructions**

List of instructions to be applied according to selected groups in installer. See reference below.

### Instruction reference
See this article: https://github.com/djey47/tdu-cp/wiki/TDUMT-Patch-Instructions-Reference
 
## Uninstall
Here is a sample install.pch file: https://gist.github.com/djey47/63fef1f5ed71e8c89339f548dfc65380

