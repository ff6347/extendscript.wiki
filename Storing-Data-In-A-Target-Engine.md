###storing data in a target engine  

For exchanging values between scripts you can make use of a `targetengine`, in which, while the program is active, data can be stored. This advanced solution can have many stumbling stones.  

Script one  



```js
    #targetengine "session01"
    var myValue = 0; // new value
        alert(myValue); // result is 0
        myValue++; // increment by 1
```


Script two  



```js
    #targetengine "session01"
        alert(myValue); // result is 1
```


Have a look at this [gist](https://gist.github.com/2654512) and this [stackoverflow question](http://stackoverflow.com/questions/14061690/what-is-targetengine)  