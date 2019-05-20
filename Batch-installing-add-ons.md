The Blender Depot importer add-on allows you to batch install add-ons in Blender. There are two parts in batch installing the add-ons which must be followed.

### Part 1: Browsing the Blender Depot platform
 - Start by going to https://blenderdepot.netlify.com/addons to browse the add-ons listed in the platform.
 - Open the add-on which you want to install.
 - Click `Add to box` to add the add-on in a box (kind of like a shopping cart).
 - Do this with all the add-ons to be installed.
 - Click the blue `Download` button in the navigation bar to download the package file.
 
This completes this part. You should now have a file called `depot-package.json` file. Don't open or edit the contents in the file. Proceed to part 2.

### Part 2: Importing the package file in Blender
 - Make sure the importer add-on is installed and activated. If not, [follow this guide](https://github.com/blenderskool/blender-depot-importer/wiki/Installation).
 - Expand the add-on in the add-ons list to view more details.
 - Click on `Import Package` button -> Select the `depot-package.json` file you downloaded in part 1 -> `Import Package`.
 - This will start the add-ons download process. **This process may take time depending on the number of add-ons, hence be patient and don't worry if Blender isn't responding.**
 - You should now be presented with a list of add-ons that the importer found in the package. If the add-on you downloaded isn't listed, please leave a 'Bug report' with add-on name/link in [this feedback form](https://forms.gle/cCbzDDaBrzUxdcnN6).
 - Select the compatible add-ons you want to install and click `Install add-ons` button.

This should install all the selected add-ons in Blender, which can now be individually activated and used.