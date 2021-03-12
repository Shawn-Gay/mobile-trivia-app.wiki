For a image off the web, a url, NetworkImage Widget is used. 

(https://gyazo.com/4a61a843393af5bb11e29db936ce9637)
-- did not work in VScode, possibly a DNS issue with finding the image


***


Or change it to-->  image: AssetImage('assets/elephant.jpg')

Make sure to call it in the pubspec.yaml and have a folder with the saved images.

***

Shortcut: child: Image.asset('assets/elephant.jpg')

Shortcut: child: Image.network('assets/elephant.jpg')
