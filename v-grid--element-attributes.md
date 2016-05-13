#### All attributes for ```<v-grid>```
Click on to go to description
* [v-current-entity.bind](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-current-entitybind)
* [v-collection.bind](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-collectionbind)
* [v-grid-context.bind](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-grid-context)
* [v-row-height](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-row-height)
* [v-header-height](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-header-height)
* [v-footer-height](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-footer-height)
* [v-resizable-headers](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-resizable-headers)
* [v-resize-also-rows](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-resize-also-rows)
* [v-multi-select](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-multi-select)
* [v-sortable-headers](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-sortable-headers)
* [v-request-animation-frame](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-request-animation-frame)
* [v-render-on-scrollbar-scroll](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-render-on-scrollbar-scroll)
* [v-header-filter](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-header-filter)
* [v-header-filter-top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-header-filter-top)
* [v-header-filter-not-to](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-header-filter-not-to)
* [v-sort-on-header-click](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-sort-on-header-click)
* [v-sort-not-on-header](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-sort-not-on-header)
* [v-row-on-draw](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-row-on-draw)
* [v-row-onclick](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-row-onclick)
* [v-row-ondblclick](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-row-ondblclick)
* [v-manual-sel](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-manual-sel)
* [v-contextmenu](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-contextmenu)


####Description on all:

---

###### **v-current-entity.bind**
* _**mandatory**_
* link your inputs to this
* do not try and set the data your self, the grid will do this


> page.js

```javacsript
//this need to be set as empty object
myCurrentEntity = {}; 
```

> page.html

```html
<v-grid>
   v-current-entity.bind="myCurrentEntity"
   ...(more attributes and <v-col></v-col)
</v-grid>

<input disabled.bind="!myCurrentEntity.index" value.bind="myCurrentEntity.name">
```
[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-collection.bind**: 
* _**mandatory**_
* bind to your collection
* must be object array
* grid will add 1 property "__vGridKey" to keep track of it when filtring/sorting/selection.
* when filtering/sorting it will not make changes to this collection but internal cloned array

> page.js

```javacsript
//you can populate this during the constructor, or later if needed, myst be
myCollection = [{name:"Will", age:18}, {name:"Jane", age:19}]; 
```

> page.html

```html
<v-grid>
   v-collection.bind="myCollection"
   ...(more attributes and <v-col></v-col)
</v-grid>
```
[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-grid-context.bind** 
* _**mandatory**_
* mandatory if you want to edit
* under myGrid.ctx are the grid context/utility function

> page.js

```javacsript
myGrid = {};

//to unlock grid for editing
unlockBtn(){
   this.myGrid.ctx.setEditMode(true)
}

//to lock grid for editing
lockBtn(){
   this.myGrid.ctx.setEditMode(false)
}

```

> page.html

```html
<v-grid>
   v-grid-context.bind="myGrid"
   ...(more attributes and <v-col></v-col)
</v-grid>
```
[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-row-height** 
* optional
* default 50
* sets the height on a row


> page.js

```javacsript
//this can be set 2 places, if this is set here the value will override what ever is in the html
myGrid = {
   configRowHeight:50
};
```

> page.html

```html
<v-grid>
   v-row-height="50"
   v-grid-context.bind="myGrid"
   ...(more attributes and <v-col></v-col)
</v-grid>
```
[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-header-height** 
* optional
* default 0
* sets the height of the header

> page.js

```javacsript
//this can be set 2 places, if this is set here the value will override what ever is in the html
myGrid = {
   configHeaderHeight:50
};
```

> page.html

```html
<v-grid>
   v-header-height="50"
   v-grid-context.bind="myGrid"
   ...(more attributes and <v-col></v-col)
</v-grid>
```
[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-footer-height** 
* optional
* default 0
* sets the height of the footer

> page.js

```javacsript
//this can be set 2 places, if this is set here the value will override what ever is in the html
myGrid = {
   configFooterHeight:50
};
```

> page.html

```html
<v-grid>
   v-footer-height="50"
   v-grid-context.bind="myGrid"
   ...(more attributes and <v-col></v-col)
</v-grid>
```

---

###### **v-resizable-headers** 
* optional
* default false

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-resize-also-rows** 
* optional
* default false

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-multi-select** 
* optional
* default none (false for single, true for multi)

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-sortable-headers** 
* optional
* default false

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-request-animation-frame** 
* optional
* default true

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-render-on-scrollbar-scroll** 
* optional
* default true

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-header-filter** 
* optional
* default false

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-header-filter-top** 
* optional
*default true

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-header-filter-not-to** 
* optional
* default ""  
* sample:"attribute1,attribute2"

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-sort-on-header-click** 
* optional
* default false

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-sort-not-on-header** 
* optional
* default ""  
* sample:"attribute1,attribute2"

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-row-on-draw** 
* optional 
* default ""  
* bind function "myRowDraw" where you can modify dummy data for display in row

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-row-onclick** 
* optional
* default ""
* bind function "myRowClick", returns data, row in main collection, and attribute

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-row-ondblclick** 
* optional
* default ""
* bind function "myRowDblClick", returns data, row in main collection, and attribute

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-manual-sel** 
* optional
* default "false"
* this disable selection with on row click. 
* to use this set fist column like this (code block under) to be able to control it.
* ```<v-grid-col v-col-width="50" v-col-type="selection"></v-grid-col>```

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---

###### **v-contextmenu** 
* optional, default "true"
* adds context menu to header where you can set other filter/clear filter
* adds context menu to cell, when grid is in edit mode you can right click on focused cell and copy cell value, and paste int into many rows

[to top](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes)

---