Hide items on layer.  
Written for [stackoverflow](http://stackoverflow.com/questions/28195462/illustrator-extendscript-hiding-paths/28208309#28208309).


```js
    // this script needs a document with some pathItems
    var doc = app.activeDocument;
    // get the layer
    var doc = app.activeDocument;
    var root = doc.layers[0];
    // just for testing purpose. Change the color
    var newRGBColor = new RGBColor();
    newRGBColor.red = 255;
    newRGBColor.green = 255;
    newRGBColor.blue = 255;
    // make all items hidden
    for (var i = 0; i < root.pathItems.length; i++) {
      var item = root.pathItems[i];
      item.hidden = true;
      item.fillColor = newRGBColor; // just for testing
    }
    // now loop all pathItems
    for (var i = 0; i < root.pathItems.length; i++) {
      var item = root.pathItems[i];
      item.hidden = !item.hidden; //make one visible
      // export visible part
      redraw();
      item.hidden = !item.hidden; // hide it again
    }
```