https://pub.dev/packages/http/changelog#0130-nullsafety0  
When using 0.13.0+ as of 3/13/21 cannot easily get an API as a string.  
--  
Response response = await get('api url');  
--  
This get request is impossible to do with 0.13.0, but works with version lowwer.  

***
