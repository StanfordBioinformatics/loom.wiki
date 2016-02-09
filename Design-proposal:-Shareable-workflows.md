# Background
Currently generic workflows, without specific inputs, only exist as text files outside of Loom. This creates some obvious limitations.

* Workflows have to be shared outside of loom, as text files
* Users have to have a method for tracking and versioning their workflows outside of Loom
* Users have to have text files available at the time of submission, where it would be simpler to refer to a workflow by name or ID
* It is difficult to know whether two runs used the same workflow

# Constraints
Defining workflows with no inputs would also create problems. In cases where standard reference files are used, it is simpler for the user to accept pre-defined inputs for those files. So there is a need to let workflows have the flexibility to define some inputs but leave others for the user to define.

# Rough outline of proposed design
* Workflow object allow for definition of inputs that will be defined at runtime, as well as inputs that are locked down in the workflow (possibly with the option to override)
* This takes the place of constants defined from the command line. Constants not contained in the workflow are a kind of input.
* A request to run an analysis is distinct from defining a workflow, and contains both a workflow and input definitions.
* Workflows should have user-friendly names and tags (e.g. for versions). The same is true for files. It should be allowed to give a specific version number to lock down what content will be used, or to leave this open.

# Detailed design - Command line client

    loom run {workflow id} #prompts for inputs
    loom run {workflow id} --inputs {/path/to/inputs.yaml|json} 
    loom upload /path/to/file.txt
    loom upload /path/to/file.txt --rename {name}
    loom upload /path/to/file.txt,path/to/glob.* --rename {name1,name2,name3} # number of names needs to be right
    loom upload --json path/to/data.json # name defaults to "data"
    loom download {file, file_array, or other data_object id}
    loom download {file, file_array, or other data_object id} --rename {local name}
    loom upload --workflow /path/to/workflow.yaml
    loom download --workflow {workflow id}
    # workflow, workflow_run_requests, workflow_runs, workflow_results, 
# Detailed design - Database models

* Workflow: Describes steps to be run but may exclude some inputs
* RunRequest: Describes a Workflow and all inputs
