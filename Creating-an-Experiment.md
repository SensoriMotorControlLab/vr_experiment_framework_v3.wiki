## Precursor
The experiment configuration such as number of blocks, number of trials in each block, and experiment type and so on are all read from a JSON file. This framework uses the UXF framework to do so. The JSON file can be found in the StreamingAssets. The structure is usually as this:
```json
{
  "experiment_name": "reach_to_target",
  "use_vr": false,
  "optional_params": [],
  "trials_in_block": [ 4, 1, 4 ],
  "per_block_task": [ "reach_to_target", "instruction", "reach_to_target" ],
  "per_block_rotation": [ 0, 0, 30 ],
  "per_block_instruction": [ null, "ins1", null ],
  "per_trial_target_angle": [ "ta1", null, "ta2" ],
  "ta1":[90,45,125, 100],
  "ta2":[50,130,70, 110],
  "ins1": "Reach to the target as fast as possible."
}
```

## Creating a JSON
**A GUI for creating the required JSON file is available [here](https://github.com/SensoriMotorControlLab/jsons_for_vef)**

Key value pairs are used to define the parameters of the experiment. Any key-value pair can be specified.

| Key | Value | Description |
|-|-|-|
|experiment_name|string|the title of the experiment|
|user_vr|boolean|is the experiment in VR|
|optional_params|object array|array of varying elements that are used in certain cases|
|per_block_task|string array|the type of experiment run in the block|
|per_block_*|any|keys with the per_block_ prefix will be associated with each corresponding block|
|per_trial_*|string|the values for keys with the per_trial_ prefix should associate with a key-value pair defined in the JSON|

Regarding the `per_block_` and `per_trial_` prefix; the objects will be added with the same key without the respective `per_block_` or `per_trial_`. For example above the `"per_trial_target_angle"` will become just `"target_angle"` and will associate with the same list in the JSON.

## Creating your first task
Task are the class that handle running the trials. You can think as a single Task as a UXF Block. That being for every block there will be a task that represents it and runs the trials for that block. All tasks inherit from the class ```BaseTask```. It is best to call the base class function for the virtual methods: `SetUp()`, `TaskBegin()`, and `TaskEnd()`. The abstract methods that must be overriden are: ```LogParameters()```. 

Within the JSON file depending on the ```per_block_task``` defined an Task object will be created. So let's create a ```BaseTask``` child class:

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
        finished = false;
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

From here within ```ExperimentGenerator``` in ```GenerateTasks()``` you need to add in the new task you added. The ```ExperimentGeneartor``` handles everything there is in creating the experiment in Unity.

```csharp
[...]
    public void GenerateTasks()
    {
        Session s = ExperimentController.Instance.Session;

        foreach (Block theBlock in s.blocks)
        {
            switch (theBlock.settings.GetString("task"))
            {
                [...]
                //so in here we add the new task we made
                //let us say in this case we defined it in the JSON
                //per_block_task as "sample" for this task
                case ("sample")
                    SampleTask sampleTask = ExperimentController.Instance.gameObject.AddComponent<SampleTask>();
                    sampleTask.enabled = false;
                    ExperimentController.Instance.Tasks.Add(sampleTask);
                    break;
            }
        }
    }
[...]
```

## More on Tasks
**steps** - experiments are broken down in steps defined by the task, there is a ```currentStep``` and ```maxSteps```

**bool incrementSteps()** - will increment to the next step, when max steps are reached the trial is done, returns ```finished```

**clean up** - ```ExperimentController``` has an array of task representing the blocks, once a task is done it moves on to the next task, the scripts are never destoryed (this is why ```TaskEnd()``` exists)

Remember tasks act like blocks. So when the next trial starts for a task (or block) ```TaskBegin()``` is called, as such it is best to reset values in here.

