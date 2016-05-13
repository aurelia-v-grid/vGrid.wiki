###### **v-current-entity.bind**
 * mandatory, link you inputs etc to this

###### **v-collection.bind**: 
* mandatory, link you inputs etc to this

###### **v-grid-context** 
* optional, mandatory if you want to edit

###### **v-row-index** 
* (not added yet) optional, supply index to use instead of grid adding one to keep control what ist displaying and not. and for selection

###### **v-row-height** 
* optional, default 50

###### **v-header-height** 
* optional, default 0

###### **v-footer-height** 
* optional, default 0

###### **v-resizable-headers** 
* optional, default false

###### **v-resize-also-rows** 
* optional, default false

###### **v-multi-select** 
* optional, default none

###### **v-sortable-headers** 
* optional, default false

###### **v-request-animation-frame** 
* optional, default true

###### **v-render-on-scrollbar-scroll** 
* optional, default true

###### **v-header-filter** 
* optional
* default false

###### **v-header-filter-top** 
* optional
*default true

###### **v-header-filter-not-to** 
* optional
* default ""  
* sample:"attribute1,attribute2"

###### **v-sort-on-header-click** 
* optional
* default false

###### **v-sort-not-on-header** 
* optional
* default ""  
* sample:"attribute1,attribute2"

###### **v-row-on-draw** 
* optional 
* default ""  
* bind function "myRowDraw" where you can modify dummy data for display in row

###### **v-row-onclick** 
* optional
* default ""
* bind function "myRowClick", returns data, row in main collection, and attribute

###### **v-row-ondblclick** 
* optional
* default ""
* bind function "myRowDblClick", returns data, row in main collection, and attribute

###### **v-manual-sel** 
* optional
* default "false"
* this disable selection with on row click. 
* to use this set fist column like this (code block under) to be able to control it.
* ```<v-grid-col v-col-width="50" v-col-type="selection"></v-grid-col>```

###### **v-contextmenu** 
* optional, default "true"
* adds context menu to header where you can set other filter/clear filter
* adds context menu to cell, when grid is in edit mode you can right click on focused cell and copy cell value, and paste int into many rows