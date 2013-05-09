Script UI is Adobes way to build user interfaces via script. This is pretty useful. To have an own panel with a button to run one of your scripts. Unfortunately the different applications make different use of it. For example in After Effects it is possible to create a panel that integrates with the rest of the UI. This is the most handy usage of it. The other applications don't allow an integration like that. For something similar you have to use the [Extension BUilder](http://www.adobe.com/de/products/cs-extension-builder.html).  

The best resource to get you started is Peter Kahrels ingenious ["Script UI for Dummies"](http://www.kahrel.plus.com/indesign/scriptui.html) Guide. This is always open on the side when I develop a UI. ;)  
Another resource that I already mentioned on the InDesign DOM is [jongwares Script Reference Guides](http://www.jongware.com/idjshelp.html). He not only extracted infos about InDesign. The script UI classes are also available as .chm files or to browse online.
Take a look into it. Its huge. That's why I wont try to cover all topics here but sometimes I encounter tricks that are worth being written down. Just as "note to self"…  



##Event Listener on user actions
Have a look [at jongwares JavaScript Reference Guide here -->](http://jongware.mit.edu/Sui/pc_Button.html#addEventListener) written for this [stackoverflow](http://stackoverflow.com/questions/16446076/how-to-detect-shift-down-when-clicking-on-scriptui-button/16448003#16448003)  

```js
    var win = new Window ('dialog'); // Build a dialog
    /**
     * First argument: the UI resource 
     * Second: the size. If it is undefined it will be calculated
     * by the size of the text
     * Third: the text that appears on the button
     */
    win.button = win.add ('button', undefined, "Button");
    /**
     * now add the event listener to the action 'click' and pass 'k'
     * as the pressed keys 
     */
    win.button.addEventListener ('click', function (k) {
          if (k.shiftKey) {
          alert("foo"); // shift is clicked
          }else{
            alert("bah"); // now its not
          }
      });
    win.show (); // show the dialog 
```