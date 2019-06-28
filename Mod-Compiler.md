# Modcompiler

## The basics
The mods of World of Code has two different states, the compiled mods, and the raw mod files. You can use the mod compiler to switch the mods between the two different kinds of mod files

### Raw files
These are the kinds of files that you can edit to make your mod, in order to get them you should put the mod compiler inside your mod folder and run it.

### Compiled mods
These are the mods that World of Code can run, as of version *b 1.0* World of Code only supports loading one mod at a time, and the name of the said mod has to be "*vanilla.woc*", these files should **never** be edited.

## Compiling
The mods of World of Code can be compiled by opening the mod compiler and then typing `compile` in the opened console window. This will take all raw files of the opened directory and compile them into a "*unnamed.woc*" file, you can then rename this file to the name you want your mod to have.

## Decompiling
The mods of World of Code can be decompiled/turned into their raw file formats, by opening the mod compiler and typing `decompile` in the opened console window. This will take all compiled mods of the directory and decompile them into their respective file formats. (WARNING: You can mix multiple mods into the same files if you have multiple mods in the folder)