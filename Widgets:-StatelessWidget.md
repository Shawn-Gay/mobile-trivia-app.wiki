To regularly see changes made, the file must be restarted/re-ran.
- This is very annoying while developing a front-end.
- JavaScript used something called nodemon to update after each save / Flutter uses Stateless Widget.


class **test** extends StatelessWidget {
  @override

  Widget build(BuildContext context) { // Build is the **Hot Reload**  Widget, by rebuilding any updates to the code, hence 'build'

    return Container(

      **... Other Widgets**

    );
  }
} 
// This is automatically refresh the view to see live updates

// auto refresh by using something called **Hot Reload**


Stateless Widgets: cannot change over time.

Stateful Widgets: can change over time.