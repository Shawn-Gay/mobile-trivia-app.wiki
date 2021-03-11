Static type programming language: Cannot change type of already declared variables (int to String).

( yes they are capital sensitive )
**Integers** use 'int'.
example:
int age = 30; // int
age = '30'; // String
print (age) // Error: ...

**Strings** use 'String'.
example:
String name = 'Shawn'; // String
name = 'bob'; // String
print(name) // 'bob'

**Booleans** use 'bool'.
example:
bool greenLight = true;

Can switch types by using a 'dynamic' tag before the declaration of the variable.
example:
**dynamic** name = 'shawn';
name = 30;
print(name) // 30