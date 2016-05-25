### All utility functions for ```v-grid-context.bind```
Click on to go to description

* [setEditMode(true/false)](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#setEditMode)
* [getEditMode()](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#geteditmode)
* [redrawGrid()](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#redrawgrid)
* [collectionChange()](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#collectionchange)
* [selection functions](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#selection)




---

#### **setEditMode**
* Grid is locked by default when its loaded

> page.js

```javacscript

myGrid = {}; //v-grid-context.bind="myGrid" in <vgrid>

attached(){

//if you want to set to grid to be open what pages shows in the attached you will need to set it inside a setTimeout
//reason for this is because the grid is also created in the attached since it need to know the client height/width of the //<v-grid> element

setTimeout(()=>{
   this.myGrid.ctx.setEditMode(true)
}


}


```

Using it with a button to open/lock

> page.js

```javascript
//To open the grid for editing you will need to call the grid context 

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

//to unlock grid for editing
unlockBtn(){
   this.myGrid.ctx.setEditMode(true)
}

//to lock grid for editing
lockBtn(){
   this.myGrid.ctx.setEditMode(false)
}

```


#### **getEditMode**
* returns true*false depending if grid is in edit mode


> page.js

```javascript

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

var isEditMode = this.myGrid.ctx.getEditMode();

```


#### **redrawGrid**
* redraws the entire grid, needed if the grid have display:none when loaded because its hidden inside a dialog not displaying


> page.js

```javascript

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

this.myGrid.ctx.redrawGrid();

```


#### **collectionChange**
* call to refresh the rows, needed after setting new selection manually or switching out columns

> page.js

```javascript

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

//get the selection
var selection = this.myGrid.ctx.collectionChange();

```


#### **selection**
* selection methods in grid


> page.js

```javascript

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

//get the selection
var selection = this.myGrid.ctx.vGridSelection;

----------------------------------------------------------------

//number of rows in the selection
selection.selectedRows;

----------------------------------------------------------------

//returns true if row in displayed rows is selected.
selection.isSelected(row)

////same as above just in binded collection
selection.isSelectedMain(row)

----------------------------------------------------------------

//deselects row passed in if selected in displayed rows
selection.deSelect(row)

//same as above just in binded collection
selection.deSelectMain(row) 

----------------------------------------------------------------

//add row to selection in displayed rows, if add to selection is not true, it replaces the old selection
selection.select(row, addToSelection)

//same as above just in binded collection
selection.selectMain(row, addToSelection)

----------------------------------------------------------------

//select rows in displayed selection, from-> to row
selection.selectRange(start, end)

//same as above just in binded collection
selection.selectRangeMain(start, end) {

----------------------------------------------------------------

//clears selection
selection.reset()

----------------------------------------------------------------

//returns array of index of the rows selected in in displayed rows
selection.getSelectedRows()

//same as above just in binded collection
selection.getSelectedRowsMain()

----------------------------------------------------------------

//pass in rows you want to select in displayed selection
selection.setSelectedRows(indexArray)

//same as above just in binded collection
selection.setSelectedRowsMain(indexArray)
```


#### **setLoadingOverlay**
* usefull when dealing with remote data

> page.js

```javascript

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

//turns it on
this.myGrid.ctx.setLoadingOverlay(true) 

//removed it
this.myGrid.ctx.setLoadingOverlay(false) 

```

#### **keepFilterOnCollectionChange**
* usefull when dealing with remote data

> page.js

```javascript

myGrid = {}; //v-grid-context.bind="myGrid"  in <vgrid>

//if you replace the "myCollection" binded but want to keep the sorting icons like they are, then call this before replacing the colelction.
this.myGrid.ctx.keepFilterOnCollectionChange() 



```