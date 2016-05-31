### How ```<v-grid-row-repeat>``` works

* This element is used for repeating html in rows only, not headers or filters
* Each row is bound to the current object of the collection itself (tempRef or rowRef), so if your collection objects have a property `name` you can bind `xxx.name` directly (tempRef or rowRef), f.i. in string interpolation like so: `${xxx.name}`.
* The object itself is also bound as a context object `rowRef` which you can use f.i. to bind to other attributes/elements which need the whole object.
* If you want to update the current collection object you do this by changing that `rowRef`object.




> page.js

``` javascript

export class sample01 {

  myCollection = [{name:"John", country:"USA"}, {name:"Lisa", country:"Holland"}, {name:"Per", country:"Sweden"}];
  myCurrentEntity = {};
  myGrid = {


  };

 editClickBtn(rowContext){
    rowContext.editable = true;
  }
  
  saveClickBtn(rowContext){
    rowContext.editable = false;
    rowContext.currentEntityRef.name = rowContext.name;
    rowContext.currentEntityRef.country = rowContext.country;
    
  }
  cancelClickBtn(rowContext){
    rowContext.editable = false;
    rowContext.name = rowContext.currentEntityRef.name;
    rowContext.country = rowContext.currentEntityRef.country;
  }
}



```

> page.html


``` html
<v-grid
        style="position:absolute;top:70px;bottom:0;right: 25px;left:25px"
        v-row-height="80"
        v-current-entity.bind=myCurrentEntity
        v-collection.bind=myCollection
        v-grid-context.bind=myGrid>

        <v-grid-row-repeat>

              <div class="col-md-5">
                <form class="form-horizontal">
                  <div class="form-group">
                    <label class="col-sm-2 control-label">Name</label>
                    <div class="col-sm-6">
                      <input class="form-control input-sm" disabled.bind="!editable"
                             value.bind="name">
                    </div>
                  </div>
                  <div class="form-group">
                    <label class="col-sm-2 control-label">country</label>
                    <div class="col-sm-6">
                      <input class="form-control input-sm" disabled.bind="!editable"
                             value.bind="country">
                    </div>
                  </div>
                </form>
              </div>
              <div class="col-md-2">
                <button style="height:50px;width:100px" click.trigger="editClickBtn($this)">edit</button>
              </div>
              <div class="col-md-2">
                <button style="height:50px;width:100px" click.trigger="saveClickBtn($this)">save</button>
              </div>
              <div class="col-md-2">
                <button style="height:50px;width:100px" click.trigger="cancelClickBtn($this)">cancel</button>
              </div>
        </v-grid-row-repeat>

      </v-grid>

```
