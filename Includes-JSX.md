###includes  
[[graphicline.png]]
To include files you need to save these to scripts with the mentioned names at the same location in the scripts panel or it wont work.  
The first file called includeme.jsx  



```js
    // includeme.jsx
    /**
     *  This file does not get execuded
     *  it only works together with
     *  inlcudehere.jsx and has to be next to it
     */
    
    // store data in this file to keep your code tidy
    // call data from the other file
    var data = {
            "pw":100,
            "ph":100,
            "anchors":[
                [  0,50],
                [ 10,60],
                [ 20,40],
                [ 30,60],
                [ 40,40],
                [ 50,60],
                [ 60,40],
                [ 70,60],
                [ 80,40],
                [ 90,60],
                [100,50]
            ]
        };
```



Now the second file called includehere.jsx  



```js
    /**
     *  includehere.jsx
     *  You have to define a path
     *  The file called includeme.jsx has to be next to
     *  This file
     */
    #include "includeme.jsx"
    
    // the variable data is in the included file
    alert ("This is the included data:\n" + data.toSource());
```
