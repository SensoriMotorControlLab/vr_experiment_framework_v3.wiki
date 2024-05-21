## ExperimentController 
Handles everything regarding the experiment such as the creation, starting and ending tasks, moving on to the next task, and ending the experiment.
### Members
|Name|Summary|Access|Type|
|----|-------|------|----|
|expLists|Dictionary of the lists for experiment defined in `ExperimentGenerator`|private|Dictionary<string, List\<object>>|
|tasks|List of the task objects that run the trials|private|List\<BaseTask>|
|scenePrefabs|The prefabs for the scene to be instanced|public|GameObject[]|
|prefabs|Dictionary of scene prefabs, key is prefab name defined in `scenePrefabs`|private|Dictionary<string, GameObject>|
|vrCtlr|The VR controller GameObject|public|GameObject|
|vrPrefab|The prefab to spawn if using VR|public|GameObject|
|currentTask|The active task|private|BaseTask|
|totalNumOfTrials|The total number of trials for the experiment|private|int|
|totalNumOfBlocks|The total number of blocks|private|int|
|useVR|Is the experiment using VR|private|bool|
|isRunning|Is the experiment running|private|bool|
### Functions
|Name|Summary|Access|Returns|
|----|-------|------|-------|
|SessionBegin(Session session)|UXF SessionBegin method|public|void|
|CenterOVRPlayerController()|Center the OVRPlayerController to the dock location|public|void|
|BeginNextTrial()|Begin the next trial, if available. On the final trial this call will end the experiment|public|void|
|TrialBegin()|UXF TrialBegin method|public|void|
|TrialEnd()|UXF TrialEnd method|public|void|
|OnSessionEnd()|UXF OnSessionEnd method|public|void|


## ExperimentGenerator
Reads in the JSON file and gets the parameters. Defines the blocks, sets values, and creates the Task objects based on these parameters. `ExperimentGenerator` is an object within the `ExperimentController` script
### Members
|Name|Summary|Access|Type|
|----|-------|------|----|
|pseudoRandomOrder |List of the order of the pseudo randomization |private | List<int>|
### Functions
|Name|Summary|Access|Input|Returns|
|----|-------|------|-----|-------|
|GenerateBlocks|Read the experiment JSON file and generate the blocks|public|n/a|n/a|
|GenerateTasks|Create task objects based on experiment settings from JSON file. When creating a new Task object, said object needs to be added here or it will not be handled|private|n/a|n/a|
|PseudoRandom|Pseudo randomizes the list of objects|private|string key: the key that corresponds to the list in the JSON to be pseudo-randomized.
Block theBlock: the block in which the pseudo-randomized list is going to be placed at|A list of objects that have been shuffled|
|GenerateIntegerList|Generates a list of integers from min to max|private|int min: the minimum range to be added to the list.
int max: the maximum range to |A list of integers from the minimum to the maximum|


## InputHandler
Handles the input (position and if applicable rotation) of connected devices. `InputHandler` handles input in two ways: as rays or spatial. Checks what input devices are connected at the start of a trial. New devices types need be defined within `CreateInputDeviceProperty(InputDevice inputDevice)`
### Members
|Name|Summary|Access|Type|
|----|-------|------|----|
|vrHands|The hands to use if using VR, the string key is the name of the hand (not necessarily the GameObject) default is LeftHand and RightHand|private|Dictionary<string, GameObject>|
|inputDevices|Dictionary of the imputed devices, the int key is level of priority (higher value means first to call), sorted by lowest priority to highest priority by default|private|SortedDictionary<int, InputDeviceProperties>|
|InputType|Defined as NONE, SPATIAL (XYZ 3D space), and RAY (raycast, usually the ray origin|public|enum|
|HIGHEST_PRIORITY|Highest priority for the InputHandler (usually VR touch controllers)|private|const int|
|HEADSET_DEVICE_NAME|Name Unity InputDevice associated with the headset device when using OpenXR|private|const string|
|MOUSE_NAME|Name Unity InputDevice associated with the mouse|private|const string|
|TOUCH_CONTROLLER_NAME|Name Unity InputDevice associated with the VR controllers when using OpenXR|private|const string|
|JSON_VR|JSON string to use VR controllers|public|const string|
|domHand|Dominant hand to track|private|string|
### Functions
|Name|Summary|Access|Returns|
|----|-------|------|-------|
|InputPositionUpdate()|Delegate for `InputDeviceProperties` position update|public|delegate Vector3|
|InputRotationUpdate()|Delegate for `InputDeviceProperties` rotation update|public|delegate Quaternion|
|CreateInputDeviceProperty(InputDevice inputDevice)|Returns InputDeviceProperty based on the passed InputDevice. Define specific device names and cases for specific devices here.|private|InputDeviceProperty| 
|UseThisDevice(string deviceName)|Called at the start of a trial, gets the key `per_block_input_name` from the JSON to set the priority of the given `deviceName` to highest priority, tries to move around devices in `inputDevices` dictionary before setting to `HIGHEST_PRIORITY`|public|void|
|GetInputDevices()|Gets the SortedDictionary inputDevices|public|SortedDictionary<int, InputDeviceProperties>|
|GetVRHands()|Gets the Dictionary `vrHands`|public|Dictionary<string, GameObject>|
|FindHandAnchors()|Finds the VR hands GameObjects (default names LeftHand Controller and RightHand Controller)|public|void|
|FindDevices()|Go through InputDevices connected, create `InputDeviceProperties` objects from found InputDevices, and adds then adds them to `inputDevices` and sets priority based on device name|public|void|
|GetHandPosition(...)|Gets position of hand, no parameter gets domHand position overload takes string to get specific hand|public|Vector3|
|GetHandRotation(...)|Gets rotation of hand, no parameter gets domHand rotation overload takes string to get specific hand|public|Quaternion|
|SetDominantHand(string newDomHand)|Set string `domHand` (should be LeftHand or RightHand)|public|void|
|GetDominantHand()|Get the dominant hand GameObject|public|GameObject|
|GetDominantHandString()|Get `domHand`|public|string|
|GetPosition(...)|Get the highest priority device connected and returns said devices position, has overload method that takes int priority and returns device position with that priority and Vector3.zero otherwise|public|Vector3|
|GetRotation(...)|Get the highest priority device connected and returns said devices rotation, has overload method that takes int priority and returns device rotation with that priority and Quaternion.identity otherwise|public|Quaternion|
|GetRayPosition()|Get the highest priority device of RAY inputType and returns said devices position, returns Vector3.zero otherwise|public|Vector3|
|IsRaycastColliding(Plane plane)|Returns true or false if the ray casting onto the plane collides|public|bool|
|GetRaycastPosition(Plane plane)|Get the hit position of a ray onto a plane|public|Vector3|
|GetSpatialPosition()|Get the highest priority device of SPATIAL inputType and returns said devices position|public|Vector3|
|GetSpatialRotation()|Get the highest priority device of SPATIAL inputType and returns said devices rotation|public|Quaternion|


## BaseTask
Handles the actual experiment (spawning prefabs, checking if location reached, incrementing a step, etc). Task is considered complete when `currentStep` equals `maxSteps`. The `ExperimentController` checks if the current task is done and when seeing so moves on to the next one if available. When creating a new task inherit from `BaseTask`.
### Members
|Name|Summary|Access|Type|
|----|-------|------|-------|
|home|Home GameObject for the experiment; this is usually the position the participant reaches to end the trial (after reaching for the target)|protected|GameObject|
|dock|Docking GameObject for the experiment; this is usually the position the participant reaches to for the start of the trial|protected|GameObject|
|plane|Plane object for the scene|protected|GameObject|
|target|Target GameObject for the experiment; this is usually the position the participant reaches to|protected|GameObject|
|cursor|The experiments cursor; used to set the CursorController cursor GameObject|protected|GameObject|
|prefabCamera|Camera for the prefab when not using VR|protected|Camera|
|taskPrefab|Prefab for the task|protected|GameObject|
|targetAngles|Angles for the target rotation|protected|List\<float>|
|currentTrial|Current trial number for the task|protected|int|
|totalTrials|Total number of trials for the task|protected|int|
|currentStep|Current step for the task, increases when actions are complete (i.e. reaching a location), and when this becomes equal to `maxSteps` the parameter `finished` = true and the task for this current number of trials is complete|protected|int|
|maxSteps|Number of steps for the task to be finished|protected|int|
|finished|Have we reached the final step|protected|bool|
|ready|Has the task been setup by calling `SetUp()`|public|bool|
### Functions
Most are virtual and are expected to be called from the child classes.
|Name|Summary|Access|Returns|
|----|-------|------|-------|
|SetUp()|Called once to setup and instantiate the task objects|public virtual|void|
|TaskBegin()|Called when the task begins|public virtual|void|
|TaskEnd()|Called when the task ends|public virtual|void|
|IncrementStep()|Increments the step returns true or false if we reached the final step|public virtual|void|
|LogParameters()|Log parameters when a trial ends|public abstract|void|


## Steps
Each task has steps (an integer) that define the progression of the experiment. There is the `currentStep` that is the stage the task is on and `maxSteps` which is the int value that the task is considered done for the trial.


## UXF
UXF has it that certain events can call certain functions. These are defined in the UXF object in the Unity Scene. This framework utilizes this feature, hence the naming convention for some of the methods. `ExperimentConttroller` handles running trials, starting the next trial, and ending the session. During all that UXFs event system is used to make the calls at each stage the experiment is at (Session being, task begin, task end, etc). 


## Session
UXF class, defines the current session reads in participant and JSON file. Defines the blocks, trials, and other parameters all set by ```ExperimentGenerator```. 
