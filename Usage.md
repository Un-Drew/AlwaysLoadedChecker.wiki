# Launching

Once installed, you can launch the tool in UI mode via `AlwaysLoadedCheckerApp.exe`.

Alternatively, you can launch the Command Line app using `AlwaysLoadedCheckerCli.exe`, but support for it is currently limited - some things on this page aren't available to it.

# Windows Defender

The first time around, Windows Defender may try to prevent you from launching the app with a big "Windows protected your PC" message. This is something it generally does for apps it doesn't recognize, and it's very prone to false positives.

Although it's a bit obscure, there is an option to bypass this warning:

![image](https://github.com/user-attachments/assets/e9358ba5-007e-4023-a1ea-dddc11a66e40)
![image](https://github.com/user-attachments/assets/cdc10fc2-d258-47ec-91b2-db7b5888ecf9)

# Initial setup

In case you missed it during installation, this tool requires Glidor's [Unreal Pacakge Decompressor](https://www.gildor.org/downloads) to work in the first place. After downloading and extracting it, the `decompress.exe` file should be placed in the app's folder, like this:

![image](https://github.com/user-attachments/assets/db810699-32a7-41a9-b4b0-309d6c7182e5)

# Settings

When you open the app, you'll be greeted with this Settings menu:

![image](https://github.com/user-attachments/assets/1ce6bef4-fb9e-4bd2-9fce-42bcc9d5a374)

This tool can work in one of 2 modes:
## 1. Simple mode
Through the given game installation, this automatically finds the files needed to check for base-game AlwaysLoaded classes (in the `HatinTimeGameContent` package).

## 2. Advanced mode
You can manually provide a custom compiled package & cooked package. Mods don't officially support a way to specify AlwaysLoaded-ness yet, so this is only here for future-proofing.

# The actual checker

Once you set up your settings and click **START CHECKER!**, if everything loads correctly, you should be greeted with this window:

![image](https://github.com/user-attachments/assets/59afbfc0-371c-466b-a980-c0858f33a653)

I used Simple mode as an example. This is where you can actually type the name of a class, and check whether that class is AlwaysLoaded!

Keep in mind, this only checks for classes from the `HatinTimeGameContent` package. Any other base-game classes (from `Core`, `Engine`, `HatinTimeGame` etc.) are all automatically AlwaysLoaded. Therefore, checking for those is not in the scope of this tool.

![image](https://github.com/user-attachments/assets/cb01b8b1-7b82-4379-9621-387fefa13dfd)

# Class logging

There's also an additional feature in the checker window, for dumping the names of the classes into a text file.

![screenie](https://github.com/user-attachments/assets/228f2f24-75cc-4c19-a184-0d258f730d61)

There's 3 versions of this:
* **All classes** - Prints all classes along with their state (`A` if AlwaysLoaded, `N` otherwise)
* **AlwaysLoaded classes only** - Only the names of AlwaysLoaded classes.
* **Non-AlwaysLoaded classes only** - Only the names of Non-AlwaysLoaded classes.

Note that only the 2nd option is available if you don't have the Modding Tools installed (or haven't provided a compiled package in Advanced mode).
