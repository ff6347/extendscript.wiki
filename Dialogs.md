```js
var diag = app.dialogs.add();
var column1 = diag.dialogColumns.add();
var txtlabel = column1.staticTexts.add({staticLabel:'Text: '});
// http://yearbook.github.io/esdocs/#/InDesign/TextEditbox
var txt = column1.textEditboxes.add(); 
var column2 = diag.dialogColumns.add();
var numlabel = column2.staticTexts.add({staticLabel:'Number: '});
// see http://yearbook.github.io/esdocs/#/InDesign/IntegerEditbox
var num = column2.integerEditboxes.add();
if(diag.show() == true){
  var numval = num.editValue;
  var numvalastxt = num.editContents;
  var txtval = txt.editContents;
  diag.destroy();
  $.writeln('numval is a ' + numval.constructor.name);
  $.writeln('numvalastxt is a ' + numvalastxt.constructor.name);
  $.writeln('txtval is a ' + txtval.constructor.name);
}

```