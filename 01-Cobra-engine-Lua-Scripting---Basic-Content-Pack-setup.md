These instructions are applicable to the following titles:
- Jurassic World Evolution
- Jurassic World Evolution 2
- Planet Coaster
- Planet Zoo

Cobra engine Content Packs
==========================

The Cobra game engine supports additional content modules called 'Content Packs'. Whenever Cobra engine finds a content pack, it will perform a set of actions to intialize it and include it to the current running game. The game will find new content packs looking for an specific Manifest file within the subfolders of the game, usually starting from '{platform}\ovldata' (where platform can be Win64, Win32, etc). One last note about loading content packs: The cobra engine will find all the modules initially through a folder search, but will load them sorted alphabetically. Consider this if you need your content to load before or after another content.

When the game finds the manifest file, it will first validate this content pack has not been loaded already. If the content pack is new, it will try loading the **Init**ialization resources, and then the **Main** data. There could be different types of content included in a single pack (Maps, animals, building elements, etc) but they all will have the same structure:
- Manifest file
- Init ovl
- Main ovl
- Other ovl files.

A content pack does not need both Init or Main ovl files, but at least one of them needs to be present.

Creating the basic mod/content pack structure
=============================================

The following instructions will show you how to create your first content pack.

## Content Pack location and folder

Navigate into the game ovldata folder and create a custom folder named after your mod. If we were to use 'ExampleContentPack' as our mod name, we will create the
``{platform}\ovldata\ExampleContentPack`` folder. 

## Adding a Manifest File 

The manifest file defines the content pack, it gives the module a name used later by the engine to bootstrap the content initialization and a unique ID used to check if the module has been loaded before. It is important that these two (name and ID) are unique for the module to load properly. 

Content of {platform}\ovldata\ExampleContentPack\Manifest.xml
```
<ContentPack version="1">
	<Name>ExampleContentPack</Name>
	<ID>9a1fce40-4dce-11ec-81d3-0242ac130003</ID>
	<Version>1</Version>
	<Type>Game</Type>
</ContentPack>
```
If you need your own UUID, you can visit this [UUID Generator](https://www.uuidgenerator.net/) to create one. It is recommended to name the content pack as the folder it is contained in to avoid module duplicates.

# Creating the Content package(s)

Inside your content pack folder, add a subfolder called Main. If you also need some initialization (will explain later) Create an Init folder too. The content of your module folder Will look like this:

```
23/11/2021  12:53    <DIR>          .
23/11/2021  12:53    <DIR>          ..
23/11/2021  12:51    <DIR>          Init
23/11/2021  13:01    <DIR>          Main
20/11/2021  08:23               160 Manifest.xml
```
Note: the size of the files might differ depending on the game title and content pack name.

# Other required or optional folders.

While you have total freedom on how to name any extra ovl files included by your package, the game engine will also look for specific files/folders inside your module, like Localisation files. If your module has strings that need translation, you will need to provide the data through a localisation folder tree for the different languages. 

## Content Pack resources

Anything inside the module ovl files will be considered a resource for the game, regardless of its mime type, however; some resources will be treated differently by the game engine precisely depending on its mime type. It is important to understand that ovl files are loaded on-demand, and therefore your resources in 'Init' will not be able to access your resources in the 'Main' ovl files, or any other ovl file your content package has that has not been loaded yet.

To begin with, we will add a harmless file without any purpose to the Main ovl file. Create the ```ExampleContentPack.txt``` inside the ```ExampleContentPack\Main``` folder and type the following in it:

```
Version: 1.0
```

# Packing your content

Now it is time to create the ovl files for your content pack. Run the Cobra-tools\ovl_tool_gui.py script and perform the following actions:

- Select the right title from the game dropdown list. 
- Click the menu File > New (or Ctrol+N) and select the ```ExampleContentPack\Main``` folder. The tool will try loadin all the known files and show the list of the ovl content.
- Click the menu File > Save (or Ctrol+S) and select the parent folder, in this case  ```ExampleContentPack\```, name the file Main.ovl. 

At this point The tool has created the ```ExampleContentPack\Main.ovl``` file from the contents of the ```ExampleContentPack\Main``` folder. Your module folder should look like this now:

```
23/11/2021  12:53    <DIR>          .
23/11/2021  12:53    <DIR>          ..
23/11/2021  12:51    <DIR>          Init
23/11/2021  13:01    <DIR>          Main
23/11/2021  13:15               769 Main.ovl
20/11/2021  08:23               160 Manifest.xml
```
Note: the size of the files might differ depending on the game title and content pack name.

Because the tool only allows the creation of an ovl file at a time, you will need to repeat this process for every folder with content in your module, and you don't need to pack folders that don't have any files on them. The tool will try to guess the name of the file based on the last folder it loaded the content from, but don't forget to double check you are using the right folder and name for your output ovl file.

# Distributing the content pack

Note: This step is only necessary if you want to share your Content Pack. 

If you want to share your content pack, you only need to distribute your Manifest.xml and OVL files. Any ovl file in a sub-folder will still require the same folder structure. Create a Zip file from your content pack folder and save it somewhere. Open your Zip file and remove any directory and file not required from it. In this example, the Zip content will look like this:

```
23/11/2021  12:53    <DIR>          .
23/11/2021  12:53    <DIR>          ..
23/11/2021  13:15               769 Main.ovl
20/11/2021  08:23               160 Manifest.xml
```
You can share this Zip file now with someone. To use it all they have to do is unzip the file inside the ```{ platform}\ovldata\ExampleContentPack``` folder.

# Final notes

Not all file types can be imported at this time. there is a [list of supported mime types](https://github.com/OpenNaja/cobra-tools/wiki/Supported-Archive-Content-File-Formats) (which might not be up to date) you can check.

The game does not load lose files from the file system, all the resources need to be imported into an ovl file, therefore you will need to repeat the packing process everytime you modify a file in your content, however; you will only need to repack the specific folder where the modified file is
