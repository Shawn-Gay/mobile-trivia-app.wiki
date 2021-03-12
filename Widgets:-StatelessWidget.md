To regularly see changes made, the file must be restarted/re-ran.
- This is very annoying while developing a front-end.
- JavaScript used something called nodemon to update after each save / Flutter uses Hot Reloading.


class **test** extends StatelessWidget {
  @override

  Widget build(BuildContext context) { // Build is the **Hot Reload**  Widget, by rebuilding any updates to the 
code, hence 'build'

    return Container(

    )
  }
}

This must be ran in non-debug mode on VScode depending on the version of Flutter.

Stateless Widgets: cannot change over time.

Stateful Widgets: can change over time.