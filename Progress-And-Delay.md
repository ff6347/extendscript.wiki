This is a simple script that demonstrates how to use progress bars and have some delay with that. Originally assembled for this [stackoverflow](http://stackoverflow.com/questions/17175341/javascript-extendscript-scriptui-temporary-window-message/17184725#17184725).  

```js
    main();
    function main(){
          var progress_win = new Window ("palette");
    var progress = progress_bar(progress_win, 2, 'Doing Something. Please be patient');
        delay(1);
          progress.value = progress.value+1;
        delay(1);
        progress.parent.close();
        }
    // delay function found here
    //found here http://www.wer-weiss-was.de/theme157/article1143593.html
      function delay(prmSec){
      prmSec *= 1000;
      var eDate = null;
      var eMsec = 0;
      var sDate = new Date();
      var sMsec = sDate.getTime();
      do {
      eDate = new Date();
      eMsec = eDate.getTime();
      } while ((eMsec-sMsec)<prmSec);
      }
    /**
     * Taken from ScriptUI by Peter Kahrel
     * 
     * @param  {Palette} w    the palette the progress is shown on
     * @param  {[type]} stop [description]
     * @return {[type]}      [description]
     */
    function progress_bar (w, stop, labeltext) {
    var txt = w.add('statictext',undefined,labeltext);
    var pbar = w.add ("progressbar", undefined, 1, stop);
    pbar.preferredSize = [300,20];
    w.show ();
    return pbar;
    }
```

