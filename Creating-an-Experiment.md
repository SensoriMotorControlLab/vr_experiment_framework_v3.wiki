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
|per_block_*|any|values defined for each block|
|per_trial_*|any|values defined for each trial|
|per_block_list_*|any|points to a list that will be pseudo randomized (see above example)|

## Where the JSON info is saved ##
For the `per_block_`, `per_trial_`, and `per_block_list` prefix; the objects will be added into `ExpList` in `ExperimentController` with the same key without the respective prefix; `per_block_`, `per_trial_`, or `per_block_list_`. For example above the `"per_block_list_target_angle"` will become just `"target_angle"` and will associate with the same values set in the JSON.

Within `ExperimentController` there is `expLists` which is a dictionary of string kets and List<object> values. All key value pairs described in the JSON will be stored here. As mentioned earlier per_block_list_target_angle can be accessed from `expLists` like this: expLists["target_angle"]. Note that the returned object is a list of object types.

Alternatively the `session` object within `ExperimentController` also has the associated block with a similar set up. So another way that already converts the list object is by doing `ExperimentController.Instance.Session.CurrenBlock.settings.GetFloat("target_angle");`. The get statement after settings depends on the type of value set up in the JSON.

## Creating a task script
The `BaseTask` class handles setting up and running the trials. This is done from `ExperimentController` which calls on functions within `currentTask`.  You can think as a single Task as a UXF Block. That being for every block there will be a task that represents it and runs the trials for that block; as such `currentTask` represents the current block. All tasks inherit from the class `BaseTask`. It is best to call the base class function for the virtual methods: `SetUp()`, `TaskBegin()`, and `TaskEnd()`. The abstract methods that must be overridden are: `LogParameters()`. Below is an example of making a new task:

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
        maxSteps = 5;

        exampleObject = GameObject.Find("ExampleObject");

        exampleFloat = 3.145f;
    }

    public override void TaskBegin()
    {
        base.TaskBegin();
        //the task start
        //set values, etc.
        exampleObject.tranform.position = home.transform.position;
    }
    
    public override void TaskEnd()
    {
        //clean up
        base.TaskEnd();

        Destroy(exampleObject);
    }

    public override void LogParameters()
    {
        //log the task parameters
        session.CurrentTrial.result["columnName"] = columnValue;
    }
}
```
## Creating a task prefab
Within the JSON file depending on the `per_block_task` defined the name will be added to a list in `ExperimentController` called `taskPrefabNames`. There should also be a respective prefab within `Assets > Resources > Prefabs` in the Unity Editor. The prefab naming convention is `Task Name + Prefab`; for example, for the ReachTask the prefab would be called ReachPrefab or for ThrowTask the prefab would be ThrowPrefab. Next attach onto the parent object in the hierarchy the script we made. So for ReachPrefab it should have a ReachTask script. `ExperimentGenerator` will handle finding the prefab in `Assets > Resources > Prefabs` and `ExperimentController` will handle creating it. `ExperimentController` than looks for and gets the `BaseTask` script on the prefab parent object; this is set as the `currentTask`. This script attached to the parent object handles the specific things in the trial such as if an object is picked up or if a certain position is reached with the VR controller for example. `ExperimentController` handles moving onto the next trial/block or stopping the experiment when finished.

So going back to the last example: the ReachPrefab prefab would have the ReachTask script component attached to the root GameObject. Then when the prefab is created, `ExperimentController` gets ReachTask script and calls `SetUp()` and begins running the trials. Also there are objects in these prefabs that also follow a naming scheme. It is best to copy a prefab from the preexisting ones and remove objects that are not needed (keeping at least the camera) and adding ones needed.

## More on Tasks
Within newly created task objects the `LogParameter()` must be overridden as it is an abstract method. The rest of the tasks functionality is up to the creator. New functions and fields can be created if needed. Calls to the parent functions for the virtual functions (`Setup()`, `TaskBegin()`, and `TaskEnd()`) are recommended to be called within the child classes. Some of these functions call to find objects that are commonly found in tasks (for example the `PrefabCamera`).

**steps** - experiments are broken down in steps defined by the task, there is a ```currentStep``` and ```maxSteps```. Once `currentSteps` equals `maxSteps` the task is complete. 

**bool incrementSteps()** - will increment to the next step, when max steps are reached the trial is done, returns ```finished```

**cleanup** - `ExperimentController` spawns the respective task prefab and destroys the GameObject once the task has completed. Prior to this deletion `TaskEnd()` is called in case there is anything else the task needs to do before the prefab with the attached script is gone.

