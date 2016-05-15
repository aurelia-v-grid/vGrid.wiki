### All attributes for ```<v-grid-col>```
Click on to go to description


* [v-col-width](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-width)
* [v-col-attribute](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-attribute)
* [v-col-read-only](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-read-only)
* [v-col-css](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-css)
* [v-col-type](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-type)
* [v-col-default-filter](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-default-filter)
* [v-col-filter-on-key](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-filter-on-key)
* [v-col-formater](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-formater)
* [v-col-edit-raw](https://github.com/vegarringdal/vGrid/wiki/v-grid-col-element-attributes#v-col-edit-raw)

###Description on all:

---

#### **v-col-attribute**
* _**mandatory**_
* collection attribute

---

#### **v-col-header**
* optional
* text in header label

---

#### **v-col-width**
* optional
* default 100

---

#### **v-col-read-only**
* optional
* default false
* with this set to true you will not ba able to edit row in grid even if in edit mode
* this will not stop anyone for editing in a input if linked to current entity
* this also stopes the context menu part hwre you can copy/past values to 1 column over several rows

---

#### **v-col-css**
* optional
* need to use mustache tag if binding to collection data {{something}}
* see on row draw event under ```<v-grid>``` for sample

---

#### **v-col-type**
* optional
* default "" <- text
* types : checkbox, selection, image
* see manual selection under ```<v-grid>``` for sample on type "selection"

---

#### **v-col-default-filter**
* optional

---

#### **v-col-filter-on-key**
* optional
* default false
* starts filtering on key press if enables/set to true
* "="  equal
* "<=" less than or equal to
* ">=" greater than or equal to
* "<" less than
* ">" greater than
* "*" contains
* "!=" not equal to
* "!*" does not contain
* "*=" begin with
* "=*" end with

---

#### **v-col-formater**
* optional
* name of the valueformater (must have toView and fromView)

---

#### **v-col-edit-raw**
* optional
* defaul = false
* used when editing numbers where you want to edit the raw value

---
