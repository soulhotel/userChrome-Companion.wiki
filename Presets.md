# What are Presets

> 🛈 Presets are a predefined list of options. It is a way for you to easily import, export, share a list of options to anywhere or anyone.

- Presets can be fetched globally via raw hosted text files using *`Import @`*
- Or Presets can be fetched locally via your local files using *`Import File`*

# Preset Buttons Overview

> 🛈 Using the Text Area in `Presets Settings`. Any formatted text (or text file) can be parsed into options.

- *`Add to Options`* Reads the Text Area and adds any options and/or folders found in it into your list of options.
- *`Overwrite Options`* Reads the Text Area (deletes all current options and/or folders) then adds any options and/or folders found in it to your list of options.
- *`Import @`* Imports options and/or folders from a URL into the Text Area.
- *`Import File`* Imports options and/or folders from a file into the Text Area.

> 🛈 You can type in options manually or import them. Then use *`Add to Options`* or *`Overwrite Options`* to add them to your list.

# Preset Format

> 🛈 As long as you follow the format example below, you can add as many options, folders, or presets as you want.

Example: [this file](https://github.com/soulhotel/userChrome-Companion/blob/09d05e8c52f4a87e3f297348495ac1f00de1fb0c/presets/preset-example#L1-L4) contains:
```
🌀 an example option
Folder: An Example Folder
  🌀 with an option inside of it
  🌀 notice how options inside of folders are indented?
```

1. Options should start as the `option`, then a `space`, then a `description` of the option
   - `(option)(space)(description)` becomes
   - `(🌀)( )(an example option)` becomes
   - `🌀 an example option`
2. Folders should start as a declaration, then the Folders name
   - `Folder: Folders name` becomes
   - `Folder: An Example Folder` becomes
   - `An Example Folder` this is a folder
3. The options inside of a folder are recognized by indentation (white space)

> 🛈 You are not limited by order. You can add options first, then folders with options, then more options, or just options, just 1, etc.

# Importing and Exporting Presets

> 🛈 Imported/Current list of options are automatically saved/restored through the extensions browser storage

1. Importing is very simple. Import a URL or a File that has formatted options. Then add them with *`Add to Options`* or *`Overwrite Options`*


![preseturl](https://github.com/user-attachments/assets/f4a4129e-88c2-4e65-8c64-68a1f30a12e9)

2. Exporting is very simple. Pressing Export Options will give you the option of Exporting your settings to the Text Area (for you to copy/paste) or to a `.txt` file (for you to save/share)

img or gif