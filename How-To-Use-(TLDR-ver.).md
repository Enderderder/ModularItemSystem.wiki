This is a tldr how to page

# Setup
#### To enable the plugin
1. Add the source files under _ProjectFolder/Plugins/ModularItemSystem_ (Create if not already exist).
2. Open _Project_.uproject with txt editor and add following code under plugins[] as shown below
```
"Plugins": [
    {
	"Name": "ModularItemSystem",
	"Enabled": true
    }
]
```
#### To use the plugin
In order to use this plugin. A `DataTable` with `ModularItemData` as row struct is required.

#### Item data table editor
* To open the editor, simply click the button in the level editor toolbar
![Item editor window button](https://imgur.com/I5UAHbB)
* Select the data table you just created in the setting to start edit items