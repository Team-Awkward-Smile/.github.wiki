While Godot is lovely, the set up process is less than ideal.

## Disabling Unnecessary Features
When opening Godot, you'll see there are some shortcuts near the top of the screen. Those are: 2D, 3D, Script, and Asset Library. 

![image](https://github.com/Team-Awkward-Smile/.github/assets/49737868/eef7c51c-1805-4b5b-806a-7ea70dee9ca6)

It's possible to hide some of those shortcuts to reduce the clutter on screen. By going to `Editor > Manage Editor Features...` and selecting (or creating) a profile, you'll be able to add and remove functionalities from the editor. When working on a purely 2D game, the 3D Editor can be disabled (and vice-versa). The Asset Library button is almost never used, so it can be disabled.

**Warning**: Do NOT disable the Script Editor feature if you're a programmer, even when working with C#. Doing so will block Godot from opening any scripts

If instead of manually adjusting each setting you prefer to use predefined ones, click the `Import` button and go to the `.profiles` folder. The profiles created for the current project are saved there, and you can select the one that matches what you want to do with Godot.

## Setting Up an External Editor
To make Godot automatically open an external text editor instead of it's built-in one, to the following:

Go to `Editor > Editor Settings > Dotnet > Editor` and select your desired editor from the list.
Then, go to `Editor > Editor Settings > Text Editor > External` and check the `Use External Editor` checkbox. Below it, paste the path to the editor's .exe. The `Exec Flags` field can be edited with the flags you want Godot to use when opening the editor, or left at it's default value