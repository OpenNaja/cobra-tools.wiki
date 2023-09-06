## Cobra™ Tools for Blender

"~~Life~~ Modding finds a way."

A toolset for blender allowing the import and export of models, textures and animations from **Planet Zoo**®, **Jurassic World Evolution**™ and **Jurassic World Evolution 2**™.


### Installation
- Supported Blender versions: [**3.2+**](https://www.blender.org/download/)
- Get the latest source of the plugin [here](https://github.com/OpenNaja/cobra-tools/archive/master.zip).
- To install the plugin with the addon installer in Blender, click `Edit` > `Preferences` > `Add-ons` > `Install...` and select the ZIP you just downloaded.

### How To Use

#### Importing Models
- `File` > `Import` > `Cobra Model (.MS2)`.

#### Exporting Models
- `File` > `Export` > `Cobra Model (.MS2)`.
- Select the source model, the exported model will be created in a subfolder called `export`.
- The arrangement of models in collections should match the original.

#### Animations
- banis: can be imported *to some extent*, not accurately, and painfully slow, no export
- manis: full support for uncompressed, compressed only imports every 32nd key frame

### Known Limitations
- No shader or material edits with blender.