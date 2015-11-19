##Create Groups  
coming soonish …  

##Find Groups
Here you can see how to find groups in a document.  

This was written for this [stackoverflow](http://stackoverflow.com/questions/17685388/selecting-textframes-inside-of-a-group-in-indesign-cs6) question.  

```js
  // This script needs:
  // - A document with one page.
  // - Some groups with textframes in them on the first page.
  var pg = app.activeDocument.pages[0]; // Get the first page of the current doc.
  var groups = pg.groups;               // Get all groups.
  var tf_ingroup_counter = 0;           // Init a counter for all textframes in groups.
  for(var g = 0; g < groups.length;g++){
      var grp = groups[g];
          for(var t = 0; t < grp.textFrames.length;t++){
              var tf = grp.textFrames[t]; 
                  if(tf instanceof TextFrame){
                      tf_ingroup_counter++; // Increment counter.
                      } // End loop textfraems in group.
          }
      } // End loop groups.
// Alert all you have found:
  alert(
    "I found on page " + pg.name +"\n" + pg.textFrames.length +
    " text frames\nOh and there are also " +
    tf_ingroup_counter+ " hidden in groups."
  );
```

Jongware also had an answer to this question that turned out to be even better.  

```js
allframes = app.activeDocument.allPageItems;
textframes = [];
for (i=0; i<allframes.length; i++)
{
    if (allframes[i] instanceof TextFrame)
        textframes.push(allframes[i]);
}
alert (textframes.length);
```