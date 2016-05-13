#### All attribute for ```<v-grid>```
see bottom for more information
* **[v-current-entity.bind](https://github.com/vegarringdal/vGrid/wiki/v-grid--element-attributes#v-current-entitybind)**
* **v-collection.bind**
* **v-grid-context**
* **v-row-height**
* **v-header-height**
* **v-footer-height**
* **v-resizable-headers**
* **v-resize-also-rows**
* **v-multi-select**
* **v-sortable-headers**
* **v-request-animation-frame**
* **v-render-on-scrollbar-scroll**
* **v-header-filter**
* **v-header-filter-top**
* **v-header-filter-not-to**
* **v-sort-on-header-click**
* **v-sort-not-on-header**
* **v-row-on-draw**
* **v-row-onclick**
* **v-row-ondblclick**
* **v-manual-sel**
* **v-contextmenu**

---

####Description on all:

###### **v-current-entity.bind**
* _**mandatory**_
* link you inputs etc to this

---

###### **v-collection.bind**: 
* _**mandatory**_
* link you inputs etc to this

---

###### **v-grid-context** 
* _**mandatory**_
* mandatory if you want to edit

---

###### **v-row-index** 
* (not added yet) optional, supply index to use instead of grid adding one to keep control what ist displaying and not. and for selection

---

###### **v-row-height** 
* optional
* default 50

---

###### **v-header-height** 
* optional
* default 0

---

###### **v-footer-height** 
* optional
* default 0

---

###### **v-resizable-headers** 
* optional
* default false

---

###### **v-resize-also-rows** 
* optional
* default false

---

###### **v-multi-select** 
* optional
* default none (false for single, true for multi)

---

###### **v-sortable-headers** 
* optional
* default false

---

###### **v-request-animation-frame** 
* optional
* default true

---

###### **v-render-on-scrollbar-scroll** 
* optional
* default true

---

###### **v-header-filter** 
* optional
* default false

---

###### **v-header-filter-top** 
* optional
*default true

---

###### **v-header-filter-not-to** 
* optional
* default ""  
* sample:"attribute1,attribute2"

---

###### **v-sort-on-header-click** 
* optional
* default false

---

###### **v-sort-not-on-header** 
* optional
* default ""  
* sample:"attribute1,attribute2"

---

###### **v-row-on-draw** 
* optional 
* default ""  
* bind function "myRowDraw" where you can modify dummy data for display in row

---

###### **v-row-onclick** 
* optional
* default ""
* bind function "myRowClick", returns data, row in main collection, and attribute

---

###### **v-row-ondblclick** 
* optional
* default ""
* bind function "myRowDblClick", returns data, row in main collection, and attribute

---

###### **v-manual-sel** 
* optional
* default "false"
* this disable selection with on row click. 
* to use this set fist column like this (code block under) to be able to control it.
* ```<v-grid-col v-col-width="50" v-col-type="selection"></v-grid-col>```

---

###### **v-contextmenu** 
* optional, default "true"
* adds context menu to header where you can set other filter/clear filter
* adds context menu to cell, when grid is in edit mode you can right click on focused cell and copy cell value, and paste int into many rows

---