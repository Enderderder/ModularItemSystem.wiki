> This is a tldr how to page

### Table of Content
- [Setup](#setup)
- [Item Data Table Editor](#item-data-table-editor)

# Setup
## To enable the plugin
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
## To use the plugin
In order to use this plugin. A `DataTable` with `ModularItemData` as row struct is required.

![DataTableRowStructSelection](https://user-images.githubusercontent.com/39473746/93776386-96d3eb80-fc77-11ea-9754-e0d2a682c048.png)

# Item Data Table Editor
* To open the editor, simply click the button in the level editor toolbar

  ![OpenEditorWindowButton](https://user-images.githubusercontent.com/39473746/93773398-342d2080-fc74-11ea-8612-a8ca7901c658.png)

* Select the data table you just created in the setting to start edit items

  ![ItemEditorSetting_DataTablePath](https://user-images.githubusercontent.com/39473746/93773727-853d1480-fc74-11ea-920e-a251352a01c0.png)

## Item datas
* Every item within the data table has a basic set of information. 
  The difference between `Name` and `DisplayName` is that `Name` cannot be the same with other data enteries while `DisplayName` can be.

  ![ItemDetail_Basic](https://user-images.githubusercontent.com/39473746/93777083-6b9dcc00-fc78-11ea-90e2-f87b508c0c03.png)

* To add extra information to the item, every item has an array container for _Item attributes_ (The type is `DataAsset`).
  
  
You will need to create a `AssetData` thats based on ``