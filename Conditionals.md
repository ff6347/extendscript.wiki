```js
    /*
    Use structures to make decisions and repetition  
    with more operators for that  
    < > <= >= == || && !=  
    */
```


####Conditional  

`if ( ){ }`  

`{ } else { }`  

`{ } else if ( ) { }`  

```js
    /*
    create conditions like this
    */

    ar a = 5;
    ar b = 7;
    ar c = 13;

    if(a > b){
        alert(b + " is smaller than " + a);
    }else{
        alert(a + " is smaller than " + b);    
    }

    if((a + b) >= c){
        alert(c);
        }else if((a + b) == (b + a)){
            alert("equal");
        }else if((a > c) && (b > c)){
            alert("combined");
    }else{
         alert("something else");
    }

if(a != "foo"){
    alert("bah!");
    }
```