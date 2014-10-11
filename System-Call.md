To get data from the web in After Effects you can make use of the system object. This works only in AE (sad but true).  

The [Socket object](http://yearbookmachine.github.io/esdocs/#/Javascript/Socket) from ExtendScript is complicated. Look at [GetURLs.jsx](http://rorohiko.blogspot.de/2013/01/geturlsjsx.html) by Rorohiko. You need to allow your script to access the network. See this [stackoverflow](http://stackoverflow.com/questions/17665920/open-web-page-in-after-effects-with-extendscript)  


```js
    # Mac Osx
    var curlcmd = "curl feeds.nfl.com/feeds-rs/schedules.json > ~/Desktop/test/schedules.json";
    var stdout = system.callSystem(curlcmd);
    $.writeln(stdout);
    var file = File("~/Desktop/test/schedules.json");
    file.open();
    var content = file.read();
    file.close();
    $.writeln(content);
```