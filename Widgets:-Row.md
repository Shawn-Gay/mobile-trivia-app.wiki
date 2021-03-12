Row can have multiple Widget containers in it, much like a Scaffold.

      body: Row(  
        children: <Widget>[  
          Text('HEllo!'),  
          FlatButton(  
            onPressed: () {},  
            color: Colors.lightBlue,  
            child: Text('Click'),  
          ),  
          Container(  
            color: Colors.cyan,  
            padding: EdgeInsets.all(30),  
            child: Text('Inside Con')  
          ),  
        ],  
      ),  

This will show: https://gyazo.com/0fb7fe3fdebf45f9392629b7f8f90eab  
At the top left of the screen, how do we fix that?..

At the very first line of the Row Widget, use an alignment similar to flexbox!  
The Alignment chart: https://gyazo.com/588db159e1e32bfe403a3a5e4bbe9fa1  

Code example -->  mainAxisAlignment: MainAxisAlignment.spaceEvenly,