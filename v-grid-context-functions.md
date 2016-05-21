### All utlity function for ```<context>```
Click on to go to description
* [v-current-entity.bind](https://github.com/vegarringdal/vGrid/wiki/v-grid-context-functions#setEditMode)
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