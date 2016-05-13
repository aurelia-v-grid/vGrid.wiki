Ive included a dummy data generator that can be used with the grid.

```javascript
//import it on page/component, inject it, and call generator

import {dummyDataGenerator} from 'data/dummyDataGenerator'

export class sample01 {
  static inject = [Element, dummyDataGenerator];
  
  constructor(element, dummyDataGenerator) {
      //get this element
      this.element = element;
  
      //this if just for giving us some data
      this.dummyDataGenerator = dummyDataGenerator;
      this.dummyDataGenerator.generateData(10000, (data) => {
        this.myCollection = data;
        this.collectionLength = this.myCollection.length;
      });
  
    }
    
};



```

