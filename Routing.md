Routing in Dart is nearly identical to JS object literals.

 Map routes = {  
'route1' : ( An imported route ),  
'route2' : ( An imported route),  
};  

routes['route1'] to call a certain route.  

Imagine Routing like a call stack in JavaScript.  
When moving from one route to another it put the newest route on the top of the routing stack,  
for example ( from bottom to top ):  
Routing Stack: [ '/home', '/settings', '/brightness' ]  
Instead of adding '/home' to get back home, everything is removed until '/home' is on top ( back buttons )   