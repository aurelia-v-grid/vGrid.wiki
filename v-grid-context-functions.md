### All utlity functions for ```<context>```
Click on to go to description
* [setEditMode](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#setEditMode)

---

#### **setEditMode**
* _**Optional**_
* Boolean
* default(false)

> page.js

```javacscript
//set it after data has been bound
getData(){
		
     this.data = [
	{name:'Test 1',phone:'555-555-1212'},
	{name:'Test 2',phone:'555-123-1222'}
     ]
     this.myGrid.ctx.setEditMode(true);
}
```
other usages

```javascript
//To open the grid for editing you will need to call the grid context 

myGrid = {}; //v-grid-context.bind="myGrid"

//to unlock grid for editing
unlockBtn(){
   this.myGrid.ctx.setEditMode(true)
}

//to lock grid for editing
lockBtn(){
   this.myGrid.ctx.setEditMode(false)
}

```