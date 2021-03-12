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