# untitled3

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.


1. Why does every Flutter screen typically use a Scaffold?
Because Scaffold instantly provides the basic structure of Material Design, such as the AppBar,
Body, and FloatingActionButton. Without Scaffold, the display would be messy.
2. Why does every Flutter screen typically use Scaffold? 
Scaffold instantly creates the basic structures of Material Design, such as the 
AppBar, Body, and FloatingActionButton.
3. Are these two MaterialPageRoute implementations equivalent? Why? 
Yes, they are equivalent because they are functionally the same.
(context) => Screen() is the full form, while (_) => Screen() uses an underscore.
If the context variable is not used within the function.
4. When should a screen use a StatefulWidget instead of a StatelessWidget? 
This is when the screen contains data that can change dynamically 
while the application is running, such as text input.


1. Error:
Flutter requires KrsScreen as a class reference, not an instantiated widget.

2. Why it happens:
There is no call to the class constructor, and Flutter and the builder expect
a function that returns a widget object, not the class type itself.

3. Fix: Add parentheses () after KrsScreen to call its constructor.



1. Why did you choose these widgets?
Icon (Icons.person): Used for the profile photo so users can see that this is the profile screen.
Text (Student Name & ID): This is a data component for students to verify their data before 
collecting their Student Registration Card (KRS).
ElevatedButton: Provides strong visual emphasis for the main navigation (moving to the KRS screen).

2. Why did you arrange them that way?
I used a Column layout wrapped in Center.
I used a column with the content centered, which will start with the student ID.
Using mainAxisAlignment: MainAxisAlignment.center ensures that the content doesn't look 
"empty" because it's centered on the screen.

3. How might this screen evolve in a real KRS system?
Dynamic Data Integration: Where the screen will be expandable to retrieve native data 
from an API or database based on the logged-in user, rather than static text.
Academic Information: Add additional information such as GPA, current semester and grades 
from semester 1 to current semester.


1. The hardest part this week: Centering the layout and understanding the flow of transitions between multiple screen files.
2. Errors encountered: A syntax error when writing ElevatedButton and a widget that initially got stuck in the top-left corner.
3. How I fixed it: Using the Center widget and mainAxisAlignment: MainAxisAlignment.center, and carefully tidying up the parentheses in the code.
4. Remaining question: How do I automatically transfer student ID data from one screen to another?