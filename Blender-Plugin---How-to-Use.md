## Cobra™ Tools for Blender

"~~Life~~ Modding finds a way."

A toolset for blender allowing the import and export of models, textures and animations from **Planet Zoo**®, **Jurassic World Evolution**™ and **Jurassic World Evolution 2**™.


### Installation
- Supported Blender versions: [**2.92+**](https://www.blender.org/download/)
- Get the latest source of the plugin [here](https://github.com/OpenNaja/cobra-tools/archive/master.zip).
- To install the plugin with the addon installer in Blender, click `Edit` > `Preferences` > `Add-ons` > `Install...` and select the ZIP you just downloaded.

### How To Use

#### Importing Models
- `File` > `Import` > `Cobra Model (.MS2)`.

#### Exporting Models
- `File` > `Export` > `Cobra Model (.MS2)`.
- Select the source model, the exported model will be created in a subfolder called `export`.
- The arrangement of models in collections should match the original.

### Known Limitations
- Same model & LOD count if you want to inject; newly created models can have any amount of meshes.
- No shader or material edits with blender.
- No animation export. Animation import is limited to Banis files and only works on some files.