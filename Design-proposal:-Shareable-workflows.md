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

# User stories

## Import workflow and run with local files as input

The user has a workflow in a json or yaml text file. She uploads this to the database. A human readable name is assigned either 1) from the --rename commandline argument, 2) from the "name" attribute in the workflow, or 3) from the file name with .yaml or .json truncated, with priority in that order.

    loom upload my_workflow.yaml
    -> Created workflow my_workflow@a9d62f3dfff35a6d5cf01ca12fb2f692e24a96c2b201b7b6518d97fcfe44d01b

The workflow specifies inputs named "input_1" and "input_2". The user runs the workflow interactively and is prompted to select the inputs.

    loom run my_workflow
    -> Select id or file path for input_1:
    ~/data/input1.txt
    -> Select id or file path for input_2:
    ~/data/input2.txt
    -> Submitted as workflow run request ab83d2839efacc2938afff0...

## Import workflow and run with local files as input, executed programmatically, with no prompts

To avoid the prompts for inputs in the example above, the user may specify the inputs at the command line as follows to avoid prompts:

    loom run my_workflow --inputs input_1=~/data/input1.txt input2=~/data/input2.txt

## Import workflow and run with files already on Loom server

In all cases above, the file path can be substituted with an input identifier (name, name:tag, name:tag@hash, name@hash, or @hash.) If there is a collision between a file identifier and a local file path, the user will be prompted to select.

    loom upload my_workflow.yaml
    -> Created workflow my_workflow@a9d62f3dfff35a6d5cf01ca12fb2f692e24a96c2b201b7b6518d97fcfe44d01b

The workflow specifies inputs named "input_1" and "input_2". The user runs the workflow interactively and is prompted to select the inputs.

    loom run my_workflow
    -> Select id or file path for input_1:
    input1.txt@86958adb2
    -> Select id or file path for input_2:
    input2.txt@a9d62f3df
    -> Submitted as workflow run request ab83d2839efacc2938afff0...

# (Obsolete. See user stores) Detailed design - Command line client

    loom run {workflow id} #prompts for inputs
    loom run {workflow id} --inputs {/path/to/inputs.yaml|json} 
    loom upload file /path/to/file.txt
    loom upload file /path/to/file.txt --rename {name}
    loom upload file /path/to/file.txt,path/to/glob.* --rename {name1,name2,name3} # number of names needs to be right
    loom upload json path/to/data.json # name defaults to "data"
    loom download file {file or file_array}
    loom download file {file or file_array} --rename {local name}
    loom download json {json or json_array}
    loom upload workflow /path/to/workflow.yaml
    loom download workflow {workflow id}
    # allow other top-level objects: workflow, workflow_run_requests, workflow_runs, workflow_results
    loom inspect {obj} {id} # This is like download but it writes summary info to stdout without downloading

# Detailed design - Database models

* Workflow: Describes steps to be run but may exclude some inputs
* RunRequest: Describes a Workflow and all inputs
