When implementing new tasks and features for the framework, base it off the MVC (Model-View-Controller) design. The following are from MDN Web Docs which gives a good summary of the whole software design aswell as each part: _MVC (Model-View-Controller) is a pattern in software design commonly used to implement user interfaces, data, and controlling logic. It emphasizes a separation between the software's business logic and display. This "separation of concerns" provides for a better division of labor and improved maintenance._

### Model
The model defines what data the app should contain. If the state of this data changes, then the model will usually notify the view (so the display can change as needed) and sometimes the controller (if different logic is needed to control the updated view).

### View
The view defines how the app's data should be displayed.

### Controller
The controller contains logic that updates the model and/or view in response to input from the users of the app.

A good example of this is the ```CursorController``` script. In the script it accounts for the actual hand of the participant (model) and displays a cursor based on certain parameters (view) and also transforms the cursor (controller). For ```CursorController``` all these behaviours are implemented into one script. Dividing it into seperate scripts is possible and is up to the developer of the script. Developing based on this design can also help with other things like seperating real and fake so issues such as logging cursor for the hand position instead of the actual hand.