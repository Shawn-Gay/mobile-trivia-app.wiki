void main(){

User userOne = User() // similar to JavaScripts 'new' Object )

// userOne.age == 18

// userOne.username == 'shawn'

userOne.login() // prints 'user has... 

}

class User {

String username = 'shawn';

int age = 18;

void login(){

print('user has logged in')
}
}

-------


void main() {
User userOne = User('shawnie', 6);
}

class User{

String username;
int age;

User(String name, int age){
this.username = name;
this.age = age;
}
}

-- can extend a class much like JavaScript! --

class SuperUser extends User{

bool isAdmin;

SuperUser( String name, int age, bool isAdmin ) : super(username, age){ 

this.isAdmin = isAdmin.

} // super is much like JavaScript's super.

void publish(){

print('published')
}
}