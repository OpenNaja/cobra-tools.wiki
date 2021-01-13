## Cobra™ Tools for Blender

"~~Life~~ Modding finds a way."

A toolset for blender allowing the import and export of models, textures and animations from **Planet Zoo**® and **Jurassic World Evolution**™.


### Installation
- Supported Blender versions: [**2.81+**](https://www.blender.org/download/)
- Get the latest source of the plugin [here](https://github.com/OpenNaja/cobra-tools/archive/master.zip).
- To install the plugin with the addon installer in Blender, click `Edit` > `Preferences` > `Add-ons` > `Install...` and select the ZIP you just downloaded.

### How To Use

#### Importing Models
- `File` > `Import` > `Cobra Model (.MDL2)`.

#### Exporting Models
- `File` > `Export` > `Cobra Model (.MDL2)`.
- Select the source model, the exported model will be created in a subfolder called `export`.
- Model names are crucial; object naming convention has to be enforced. The object name suffix `_modelX` (with `X` being an integral number) determines which MDL2 model is targeted.

### Known Limitations
- Same model & LOD count.
- No shader or material edits with blender.
- No animation export. Animation import is limited to Banis files and only works on some files.