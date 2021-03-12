StatefulWidgets are dynamic widgets that can have variables/states changing inside of them.

a variable can be set in a StatefulWidget and changed using an onPressed(){} function. However,  
variable++ will not change the variable/state.  

To update the state you must use syntax similar to react  

example:

setState((){  
variable++  
})  