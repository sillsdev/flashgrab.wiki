The originals of photos and audiorecordings are often huge files. Usually, you'll want to shrink Anki's copies down to manageable sizes, after backing up the originals. If you have very many of them, batch-editing software is the most efficient way to do the shrinking.

### Backing up


Back up your `collection.media` folder first. This is especially important if you've directly created any media files while editing in Anki, as those may be your only copies.

* Paste this path, `%userprofile%/Documents/Anki`, into Windows Explorer's address bar and hit Enter. By default, the media folder is `User 1/collection.media`. (If you are actively using FlashGrab, you may need to [[leave your username set to this default|https://github.com/sillsdev/flashgrab/issues/5]].)

* Right-click your `collection.media` folder, then Send to / Compressed (zip) file. Rename the resulting backup file to include a date/description.


### Finding your original media files

Anki requires that all media files be in your `collection.media` folder. They must all be crammed together, and not in subfolders, so any images pulled in by FlashGrab will be given names starting with the deck name, e.g. `lift-dictionary_house.jpg`. This is also a good practice for any media files you add to Anki. Sorting by filename makes it much easier to edit or delete related media files.

In its internal database, Anki just stores the names of the files, surrounded by the special formatting that indicates a link to an image or audio file. So, **it is quite safe and proper to modify those media files directly, provided you don't change the file names**.

If you are using FlashGrab to 'pull' you data from elsewhere, you should perform the resizing on the originals (e.g. `house.jpg` in a WeSay or FLEx project) and then do a fresh sync to pull the newly-shrunk files into Anki.

If you are not using FlashGrab, you should perform the resizing directly on the files in `collection.media` (after making a backup, of course). Note that even if the files originally came from somewhere else on your hard drive (such as `%userprofile%/Pictures`) Anki will automatically make its own copy in `collection.media`.

### Resizing images using IrfanView

[[IrfanView|http://www.irfanview.com/]] is free and full of features, and even with its bundle of addons, it's not a big download. It can process multiple images at once--this is mainly useful for shrinking or standardizing the sizes of images.

* In IrfanView, choose File, Batch Conversion...

* Manually browse to the location of the files, which is typically `%userprofile%\Documents\Anki\User 1\collection.media`, using the Look In field. Or, you can paste a folder path directly into the File Name field.

* Choose a target location. If you've made a backup of `collection.media`, it's simplest to click the "Use Current" button and just overwrite the existing files in situ.

* Set the `Output format` to the same file type as the original (typically JPG for photos, PNG otherwise). The reason for not changing the file type is because it would change the file name. NOTE: Irfanview can do type conversions too, all in one swoop, but these are best done **before** ever bringing the files into Anki.

* Select the files to be processed, pressing Add (or Add All) to have the batch process edit them. You can use Shift or Ctrl to select a group of files, but remember to still click the Add button afterwards. It's often helpful to switch the file view to `View / Details` mode and make sure it's sorted properly.

* Open the Advanced Options dialog and tick Resize. Choose to `Set long side` to a small size (240px is pretty good for laptops). For JPG, also set the regular options to be somewhat compressed.

* Click `Start Batch`.

* Go to the target folder in Windows Explorer, do a Refresh (F5), and verify that the output files are small enough and look ok. Do some spot-checking in Anki as well, by drilling a bit with those cards.


### Resizing audio files using Audacity

Audio files can likewise be resized en masse using a program such as [[Audacity|http://audacity.sourceforge.net/]] (or [[Audacity Portable|http://portableapps.com/apps/music_video/audacity_portable]].


