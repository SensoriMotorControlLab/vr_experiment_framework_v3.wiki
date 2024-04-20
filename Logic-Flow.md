### ExperimentController 
Handles everything regarding the experiment such as the creation, starting and ending tasks, moving on to the next task, and ending the experiment. ```ExperimentController``` is a singleton class.

### ExperimentGenerator
Reads in the JSON file and gets the parameters. Defines the blocks, sets values, and creates the Task objects based on these parameters. ```ExperimentGenerator``` is an object within the ```ExperimentController``` script

### InputHandler
Handles the input (position and if applicable rotation) of connected devices. ```InputHandler``` handles input in two ways: as rays or spatial. Checks what input devices are connected at the start of a trial. 

### BaseTask
Handle the actual experiment. Runs the experiment based on the parameters until everything is met. The ```ExperimentController``` checks if the current task is done and when seeing so moves on to the next one if available.

### Steps
Each task has steps that define the progression of the experiment. Once ```maxSteps``` is reached the task is finished **for that trial**.

### UXF
UXF has it that certain events can be called using UXF. This framework utilizes this feature, hence the naming convention for some of the methods. However UXF does not observe and handle the task itself. That being you can not define to UXF when a trial is done. Instead a call has to be made using the ```session``` (located in ```ExperimentController```) to tell it the trial is done. For UXF ```Session```, ```Block```, and ```Trial``` have similar methods such as get and set methods. 

### Session
UXF class, defines the current session reads in participant and JSON file. Defines the blocks, trials, and other parameters all set by ```ExperimentGenerator```. 
