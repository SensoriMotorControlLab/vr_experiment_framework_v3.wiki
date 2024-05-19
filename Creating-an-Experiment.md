## Precursor
This framework uses [UXF](https://immersivecognition.com/unity-experiment-framework/) to set up and run experiments. The experiment configuration such as number of blocks, number of trials in each block, experiment type, and so on are all read from a JSON file using UXF. The JSON file can be found or created in the StreamingAssets directory. The structure for a the JSON is usually like this:
```json
{
  "session_1": {
    "experiment_name": "reach_to_target",
    "use_vr": false,
    "optional_params": {
        "linkPseudoRandom": [
          "per_block_list_target_angle"
    ]},
    "trials_in_block": [ 4, 1, 4 ],
    "per_block_task": [ "reach", "instruction", "reach" ],
    "per_block_input_name": [ "mouse", "mouse", "mouse" ],
    "per_block_rotation": [ 0, 0, 30 ],
    "per_block_instruction": [ null, "ins1", null ],
    "per_block_list_target_angle": [ "ta1", null, "ta2" ],
    "ta1":[90,45,125, 100],
    "ta2":[50,130,70, 110],
    "ins1": "Reach to the target as fast as possible."
  },
  [...]
}
```

## Creating a JSON
Key value pairs are used to define the parameters of the experiment. Other key-value pairs can be specified, preferably within `optional_params` but it can be specified outside it. Below are some of the minimum expected key-value pairs.

| Key | Value | Description |
|-|-|-|
|experiment_name|string|the title of the experiment|
|user_vr|boolean|is the experiment in VR|
|optional_params|object array|array of varying elements that are used in certain cases|
|per_block_task|string array|the type of experiment run in the block|
|per_block_*|any|keys with the per_block_ prefix will be associated with each corresponding block|
|per_trial_*|any|the values for keys with the per_trial_ prefix should associate with a key-value pair defined in the JSON|

Regarding the `per_block_` and `per_trial_` prefix; the objects will be added with the same key without the respective `per_block_` or `per_trial_`. For example above the `"per_block_list_target_angle"` will become just `"list_target_angle"` and will associate with the same list value in the JSON.

## Creating your first task
The `BaseTask` class handles setting up and running the trials. This is done from `ExperimentController` which calls on functions within `currentTask`.  You can think as a single Task as a UXF Block. That being for every block there will be a task that represents it and runs the trials for that block; as such `currentTask` represents the current block. All tasks inherit from the class `BaseTask`. It is best to call the base class function for the virtual methods: `SetUp()`, `TaskBegin()`, and `TaskEnd()`. The abstract methods that must be overridden are: `LogParameters()`. 

Within the JSON file depending on the `per_block_task` defined a Task object will be created. The child class must be defined in `ExperimentController` (shown in the next example). So let's create a `BaseTask` child class:

```csharp
public ExampleTask : BaseTask
{
    //object parameters

    public ExampleTask()
    {
        //specify the name of task
        experimentMode = "example_task"
    }

    void Update()
    {
        //class specific update code
    }

    public override void SetUp()
    {
        base.SetUp();
        //setup the task
        //instantiate objects, think of it like Start()
        finished = false;
        currentStep = 0;
        maxSteps = 5;

        currentTrial = 0;
        totalTrials = expController.Session.CurrentBlock.trials.Count;
    }

    public override void TaskBegin()
    {
        base.TaskBegin();
        //the task start
        //set values, etc.
        currentStep = 0;
    }
    
    public override void TaskEnd()
    {
        //clean up
        base.TaskEnd();
    }

    public override void LogParameters()
    {
        //log the task parameters
    }
}
```

From here within `ExperimentController` in `Start()` you need to add in the new task you added into `taskDict`. See below for how. There should also be a respective prefab within `Assets > Resources > Prefabs` in the Unity Editor. The prefab naming convention is `(the dictionary string) + Prefab`; for example, for the ReachTask the prefab would be called ReachPrefab or for ThrowTask the prefab would be ThrowPrefab. There are objects in these prefabs that also follow a naming scheme. It is best to copy a prefab from the preexisting ones and remove objects that are not needed (keeping at least the camera) and adding ones needed.

```csharp
[...]
    public void Start()
    {
        [...]

        taskDict["slingShot"] = new SlingshotTask();
        taskDict["reachToTarget"] = new ReachTask();
        taskDict["instruction"] = new InstructionTask();
        taskDict["example"] = new ExampleTask(); //The prefab would then be called ExamplePrefab
    }
[...]
```
Now within the newly created ExampleClass the `LogParameter()` must be overridden as it is an abstract method. The rest of the tasks functionality is up to the creator. New functions and fields can be created if needed. Calls to the parent functions for the virtual functions (`Setup()`, `TaskBegin()`, and `TaskEnd()`) are recommended to be called within the child classes. Some of these functions call to find objects that are commonly found in tasks (things such as the `PrefabCamera`).


## More on Tasks
**steps** - experiments are broken down in steps defined by the task, there is a ```currentStep``` and ```maxSteps```. Once `currentSteps` equals `maxSteps` the task is complete. 

**bool incrementSteps()** - will increment to the next step, when max steps are reached the trial is done, returns ```finished```

**cleanup** - `ExperimentController` has an array of task representing the blocks, once a task is done it moves on to the next task, the scripts are never destroyed. Cleanup for assets for a task are handled by `TaskEnd()` for the respective task.

