# Background
## Internal pipeline definition

Although we have a working pipeline definition, it can be confusing to write. For example, consider this simple parallel workflow example:

>{
>  "requester": "someone@example.net", 
>  "workflows": [
>    {
>      "name": "scatter_gather_workflow",
>      "steps": [
>        {
>          "environment": {
>            "docker_image": "ubuntu"
>          }, 
>          "command": "echo hello > hello.txt; echo world > world.txt;",
>          "name": "scatter",
>          "resources": {
>            "cores": "1", 
>            "memory": "1GB"
>          }, 
>          "output_ports": [
>            {
>              "name": "txt",
>	      "is_array": true,
>              "glob": "*.txt"
>            }
>	  ]
>	},
> 	{
>          "environment": {
>            "docker_image": "ubuntu"
>          }, 
>          "command": "echo x_`cat {{ input_ports.txt.file_name }}` > {{ output_ports.txt.file_name }}",
>          "name": "process1",
>          "resources": {
>            "cores": "1", 
>            "memory": "1GB"
>          }, 
>	  "input_ports": [
>	    {
>	      "name": "txt",
>	      "file_name": "in.txt"
>	    }
>	  ],
>          "output_ports": [
>            {
>              "name": "txt",
>	      "file_name": "with_prefix.txt"
>            }
>	  ]
>	},
> 	{
>          "environment": {
>            "docker_image": "ubuntu"
>          }, 
>          "command": "echo `cat {{ input_ports.txt.file_name }}`_x > {{ output_ports.txt.file_name }}",
>          "name": "process2",
>          "resources": {
>            "cores": "1", 
>            "memory": "1GB"
>          }, 
>	  "input_ports": [
>	    {
>	      "name": "txt",
>	      "file_name": "in.txt"
>	    }
>	  ],
>          "output_ports": [
>            {
>              "name": "txt",
>	      "file_name": "with_suffix.txt"
>            }
>	  ]
>	},
>        {
>          "environment": {
>            "docker_image": "ubuntu"
>          }, 
>          "command": "cat {% for file in input_ports.txt %}{{ file.file_name }} {% endfor %} > {{ output_ports.result.file_name }}",
>          "name": "gather",
>          "resources": {
>            "cores": "1", 
>            "memory": "1GB"
>          }, 
>          "input_ports": [
>            {
>              "name": "txt",
>	      "is_array": true
>            }
>	  ],
>	  "output_ports": [
>	    {
>	      "name": "result",
>	      "file_name": "result.txt"
>	    }
>          ]
>        }
>      ],
>      "data_pipes": [
>        {
>       	  "source": {
>	    "step": "scatter",
>	    "port": "txt"
>	  },
>	  "destination": {
>	    "step": "process1",
>	    "port": "txt"
>	  }
>        },
>        {
>       	  "source": {
>	    "step": "process1",
>	    "port": "txt"
>	  },
>	  "destination": {
>	    "step": "process2",
>	    "port": "txt"
>	  }
>        },
>        {
>       	  "source": {
>	    "step": "process2",
>	    "port": "txt"
>	  },
>	  "destination": {
>	    "step": "gather",
>	    "port": "txt"
>	  }
>        }
>      ]
>    }
>  ]
>}

Problems with this language:

1. JSON is less readable than YAML
2. Multiple workflows in one request is unnecessarily confusing
3. Explicitly defining data bindings and data pipes is cumbersome and unneeded
4. Uploading files from a local path is separate from defining files in workflow. This is error prone and inconvenient.

## Isaac’s simplified pipeline definition language

Isaac’s simplified pipeline definition language offers a large improvement in writability but does not currently support arrays and parallel workflows. Here every reference to a file in a pipeline uses the file’s name, or the same template expression that will give rise to the file name. After specifying a file import:

           "imports": [
                "${input_dir}/${inputbamfile}",
                "${resource_dir}/${reference}",
    ...

The file can be consumed in an input_port, or command within a step:

            "steps": [
                {
                    "command": "samtools bam2fq ${inputbamfile} > ${samplename}.fastq",
                    "environment": {
                        "docker_image": "${samtools_container}"
                    },
                    "input_files": [
                        "${inputbamfile}"
                    ],
                    "name": "bam2fq",
                    "output_files": [
                        "${samplename}.fastq"
                    ],
                    "resources": {
                        "cores": "1",
                        "memory": "10GB"
                    }
                },
    ...

The challenge is to make it as simple as possible for users to express a pipeline while unambiguously defining complex workflows including file arrays and parallel steps. If certain features are hidden from the simplified workflow language, it must also be possible to work directly with the internal workflow definition language to access these features.

# Proposal

## YAML or JSON support

Both YAML and JSON formats are supported. They are read into a python object by the client and treated identically.

## Simplified language or internal workflow definition

The client will accept a simplified workflow definition, using a workflow definition language with conveniences not possible in the internal workflow definition (such as specifying files by local path).

The internal workflow definition will continue to reflect exactly the internal database representation of a workflow object, and this will also be accepted by the client.

The client will determine which schema is being used and handle it accordingly.

## Nomenclature

It is confusing and verbose to refer to “user-facing/simplified workflow definition language” versus “full workflow definition language”. How can we distinguish between these?

Answer: Having two definition languages is confusing no matter what we call them. If we must expose the internal workflow model, let it be an undocumented feature. We should work to make all features available through a single interface, which we simply call a “workflow”. The internal workflow model can be referred to as a workflow model or workflow database model or workflow object.

## Singular/plural keys

Many options are valid with one value or with a list of values. We note the following scenarios:

_The option is logically a list, even though it may contain only one item. Using the singular form could falsely imply to the user that the relationship is one-to-one._ 

This applies to:

* steps
* inputs
* outputs
* stepinputs
* stepoutputs
* constants

In this case, only the plural key is used, and its value must be a list.

_Depending on the usage, the option may either be logically singular or logically a list; there is a distinction between singular and plural forms in common language._ 

This occurs where the user may be working with either a File or a FileArray. This applies to these keys:
* id / ids
* path / paths

In this case, the two forms are treated as synonyms, and either form may accept either a single value or a list.

_Same as above, but only one word form makes sense in common language._

This applies to these keys:

* contents
* rename

In this case, to avoid breaking the pattern above, especially for non-English speakers, we apply the same rule as above but do not document the key that is non-standard English. The following keys are aliases, with the preferred, documented form in bold:

* content / **contents**
* **rename** / renames

## Proposed Workflow Schema

* name
* constants: [list of constants]
* inputs: [list of inputs]
* steps: [list of steps]
* outputs: [list of outputs]

### name

The workflow name enhances browsability of runs and results. The full name is generated by adding this suffix to a time stamp. If the name is not provided, the workflow ID is used instead.

### constants

Constants define string values that can be substituted into other string values in the workflow. For simplicity, constants can be defined only at the workflow level, not at the level of steps. This is analogous to the Java convention of declaring all constants at the top of a class. In order to make it clear that constants are relevant to a particular step, a user might develop her own convention for naming constants, such as [step_name]_[constant_name].

Any constant defined in the workflow can be overridden at the command line with this syntax:

    loom run workflow.yaml my_constant=my_value

Constants defined with null values in the workflow must be defined at the command line. Note that empty string values are allowed and are not considered null.

Specifying a constant at the command line when it is not declared in the workflow will cause an exception.

### inputs

Each input definition must describe 
* how to locate the file (on disk, or in the Loom database), using a File "id" from loom or a local “path”.
* what channel the file flows into, using an “into” declaration.

Each input may optionally describe
* A new name to apply to the file or to each file in an array. When an input is specified by the hash of contents, no filename exists and the “rename” option is required.

Here are some examples:

    inputs:
     -
      # Select a file from a local path
      path: /here/is/my/file.txt
      into: file1_in
      # rename is optional.
     -
      # Select a file by DataObject ID from the Loom server
      id: 2205e48de5f93c784733ffcca841d2b5
      into: file2_in
      # rename is optional.
     -
      # Select a file by DataObject ID from the Loom server, including the file name
      # This improves human readability and will error if the DataObjectID does not exist with the given filename.
      id: filename.txt@2205e48de5f93c784733ffcca841d2b5
      into: file2_in
      # rename is optional.
     -
      # Select a FileArray by DataObject ID from the Loom server
      id: 2205e48de5f93c784733ffcca841d2b5
      into: array1_in
      # rename is optional.
     -
      # Select a FileArray by a single glob pattern using wildcards
      path: /here/are/my/files/*.txt
      into: array1_in
      # rename is optional.
     -
      # Select a FileArray with a list of glob patterns with or without wildcards
      path: 
       -
        one_input/file1.txt
        other_inputs/*.txt
      into: array2_in
      # rename is optional.
     - 
      # Select a file by FileContents ID from the Loom server
      contents: md5$b1946ac92492d2347c6235b4d2611184
      # rename is required
      rename: “my_file.txt”
      into: hello_file_in
     - 
      # Select a FileArray by a list of FileContents ID’s from the Loom server
      contents:
       -
        md5$b1946ac92492d2347c6235b4d2611184
        md5$591785b794601e212b260e25925636fd
      # rename is required since FileContents has no name
      rename:
       - 
        hello.txt
        world.txt
      into: hello_world_array
     - 
      # Select a FileArray by a list of FileContents ID’s from the Loom server
      contents:
       -
        md5$b1946ac92492d2347c6235b4d2611184
        md5$591785b794601e212b260e25925636fd
      # Rename is required. Here we use the built-in file index variable
      rename: my_file_{{ index }}_of_{{ array_length }}.txt
      into: hello_world_array
     -
      # Select or create a FileArray by a list of File ID’s from the Loom server
      # contents. This gives the option of using filenames in the ID’s to improve readability.
      ids: 
       -
        file1.txt@2205e48de5f93c784733ffcca841d2b5
        file2.txt@bdfe5866378f7bbef40a7eb5b6854e5e
      # rename is optional.
      into: my_array

In the examples above, “rename” is used only where it is required. However, “rename” can be used in any of these cases in order to override the existing file name.

### outputs

Each output definition must describe:

* What channel the output flows out of, using a “from” declaration

Optionally, each output describes:

* A new name to apply to the file or to each file in an array using the "rename" option. This is never required.

Here are some examples:

    outputs: 
     -
      from: final_result_out
      rename: final.out
     -
      from: my_result

### steps

Steps must contain the following components:

* environment
* command

Steps may contain the following components:

* resources
* stepname
* stepinputs
* stepoutputs
* interpreter

Note that input declaration can be omitted when no inputs exist, and likewise for outputs. This is possible but unusual. More commonly, the stepinput declarations may be implicit (but not the stepoutputs), where a reference to an input is found in the command, for example:

    command: cat {{ file_1 }} {{ file_2 }} > {{ merged_text }}

will generate inputs file_1 and file_2, even if these are not explicitly declared. (Caveat: Inputs have to come from somewhere, so although the stepinputs may be implied, an "inputs" declaration in the workflow must define file_1 and file_2. ) 

It is not always feasible to use implicit definition of stepinputs. In some cases, using additional options (e.g. rename or array_handling) necessitates an explicit stepinput definition. In other cases, the filename does not appear explicitly in the command, forcing a separate declaration. (e.g. “samtools index genome.bam” would require an explicit declaration for the output file genome.bam.bai).

#### stepname

The step name enhances browsability of runs and results. The full name is generated by adding the specified name as a suffix to a time stamp. If the name is not provided, the step ID is used instead.

#### environment

Currently the only type of environment supported is a docker container. The examples below show how a Docker environment is defined:

    # Using a global repo name
    environment:
     docker_image: ubuntu

    # Using a username and repo name
    environment:
     docker_image: isaacliao/bwa-0.7.4

    # Using a tag
    environment:
     docker_image: ubuntu:14.04

    # Appending an image ID
    # Here the tag is optional, but the repo name is required. 
    environment:
     docker_image: ubuntu:14.04@c4bea91afef3

#### command

Command may be a single or multi-line expression to be executed in bash or by another interpreter if one is specified. Here are some examples:

    # single-line command
    command: echo test > {{ result }}

    # long single-line command split across lines
    command: >
     process_file.py 
     very_long_text_here_such_that_my_line_is_starting_to_get_crowded.txt

    # multiple-line command
    command: |
     echo test > {{ result }}
     echo 123 >> {{ result }}

#### resources

The resources declaration optionally defines each of the following:

* cores
* memory
* disk

Here is an example:

    resources:
     cores: 3
     memory: 1G
     disk: 1T

#### stepinputs

A stepinput maps a data channel to a local file path. 

However, this is not required, and definition of stepinputs can be implicit. If the user does not give a "rename" value, the existing filename will be used.

A common scenario is to use something like "{{ my_channel_name }}" in the command. This will implicitly create a stepinput with {"from": "my_channel_name"} and no "rename" value.

Here are some examples:

    stepinputs:
     -
      from: bam_in
     - 
      from: text_in
      # The rename option is used to change the local filename at runtime
      rename: input.txt
     -
      from: array_in
      # for_each is default so the next line is not needed.
      array_handling: for_each
      rename: “input{{ index }}.txt”
     -
      from: array_in
      array_handling: merge
      rename:
     -
      file1.txt
      file2.txt

#### stepoutputs

Outputs give a file path or glob pattern to match a File or FileArray. Here are some examples.

    stepoutputs:
     -
      path: result.txt
      into: result_out
      # rename is optional
     -
      into: array_out
      path: *.out
      # rename is optional
     -
      into: array_out
      path: file??.txt,file100.txt
      # rename is optional

If no "path" is given, the filename is created from the name of the channel. For example, given this command:

    write_data.sh > {{ data_txt }}

if the "stepoutput" declaration does not set a "path" for the data_txt, the channel name (data_txt) is converted into a file name by replacing underscores with periods, resulting in a filename of "data.txt".

#### interpreter

The default interpreter is bash. Other interpreters may be supplied as executables on the path or as absolute paths to the interpreter, e.g. “python” or “/usr/bin/python”.

For example:

    interpreter: python

## Parallel workflows

Parallel workflows are created by iterating over one or more FileArrays. To initiate a loop, a step accepts an array into a stepinput with {“array_handling": "for_each”}. To end a loop, a step accepts the loop output into a stepinput set to {“array_handling": "merge”}.

It is not necessary to explicitly designate inputs or outputs as arrays or scalars. Outputs create arrays if the “path/paths” declaration finds multiple files. Inputs expect individual files by default. If they receive an array, they resort to the default {“array_handling": "for_each”} behavior and operate on each member of the array, unless they are flagged as {“array_handling": "merge”}, in which case they operate on the entire array of input files at once.

More complicated scenarios are possible when multiple inputs on one step receive an array. If two inputs in the same step receive arrays of the same length, either dot-product or cross-product could be expected. With more than two arrays, even more methods of merging the arrays are possible.

We choose to ignore the more complicated possibilities until we see use cases that require them. To handle the more simple cases, we implement the following behavior scenario:

_Any number of ports with “for_each” type, receiving a FileArray of _n_ Files (where _n_ is consistent across all for_each ports receiving an array), plus any number of ports receiving a single file, plus any number of ports with "array_handling" set to "merge"_

In this case, dot-product behavior will be executed, resulting in _n_ runs for this step.

## Command syntax in merge steps

In merge steps, the template call “{{ _myinputname_ }}” returns an array. Complex behaviors can be implemented using the Jinja2 template language. For example:

    command: mycmd {% for file in test_input %} Input={{ file }}{% endfor %}

However, in order to avoid complex template syntax for almost all common scenarios, we set the default rendering to a space-separated list, and provide the "separator" convenience function to accommodate other separators. Below are some examples of commands that operate on merged file arrays.

    # Space separated list
    command: cat {{ array_in }} > merge.txt
    # Comma separated list
    command: cat {{ array_in.separator(', ') }} > merge.txt
    # Complex example
    command: mycmd Input={{ array_in.separator(' Input=') }}

# Examples

## Simple nonparallel workflow with no implicit definitions

    inputs:
     -
      path: /local/path/to/hello.txt
      into: hello_txt
     -
      path: /local/path/to/world.txt
      into: world_txt
    outputs:
     -
      from: helloworld_txt
    steps:
     -
      command: cat {{ hello_txt }} {{ world_txt }} > {{ helloworld_txt }}
      environment:
        docker_image: ubuntu
      stepinputs:
       -
        from: world_txt
       -
        from: hello_txt
      stepoutputs:
       -
        path: helloworld.txt
        into: helloworld_txt

## Simple nonparallel workflow with implicit definitions

This workflow uses implicit features to minimize the amount of text required to define a pipeline. Stepinputs are implicitly created. The workflow inputs do not explicitly declare channel names but implicitly accept "hello_txt" and "world_txt" as channel names. The workflow accepts defaults for resource definitions and does not give a workflow name or a step name. The result is a very succinct workflow definition.

    inputs:
     - path: /local/path/to/hello.txt
     - path: /local/path/to/world.txt      
    outputs:
     - from: helloworld_txt
    steps:
     - command: cat {{ hello_txt }} {{ world_txt }} > {{ helloworld_txt }}
       environment:
         docker_image: ubuntu
       stepoutputs:
        - into: helloworld_txt

## Simple nonparallel workflow with explicit definitions

Here is the same workflow as above but with no implicit definitions.

    name: helloworld
    inputs:
     - path: /local/path/to/hello.txt
       into: hello_txt
     - path: /local/path/to/world.txt
       into: world_txt
    outputs:
     - from: helloworld_txt
    steps:
     - stepname: mergetext
     - command: cat {{ hello_txt }} {{ world_txt }} > {{ helloworld_txt }}
       environment:
         docker_image: ubuntu
       stepinputs:
        - from: hello_txt
        - from: world_txt
       stepoutputs:
        - into: helloworld_txt
          path: helloworld.txt

## Simple nonparallel workflow with explicit definitions and renames

Here is the same workflow again but taking every opportunity to rename a file:

    name: helloworld
    inputs:
     - path: /local/path/to/hello.txt
       into: hello_txt
       rename: hello_in.txt
     - path: /local/path/to/world.txt
       into: world_txt
       rename: world_in.txt
    outputs:
     - from: helloworld_txt
       rename: helloworld_out.txt
    steps:
     - stepname: mergetext
     - command: cat {{ hello_txt }} {{ world_txt }} > {{ helloworld_txt }}
       environment:
         docker_image: ubuntu
       stepinputs:
        - from: hello_txt
          rename: input1.txt
        - from: world_txt
          rename: input2.txt
       stepoutputs:
        - into: helloworld_txt
          path: merged.txt
          rename: helloworld.txt

## Simple nonparallel workflow with hashes

    constants:
     - hello_file: ~
    inputs:
     - path: {{ hello_file }}
       into: hello_txt
     - id: world.txt@0ba0af9cc462
       into: world_txt
    outputs:
     - from: helloworld_txt
    steps:
     - command: cat {{ hello_txt }} {{ world_txt }} > {{ helloworld_txt }}
       environment:
         docker_image: ubuntu:14.04@c4bea91afef3
       stepinputs:
        - from: world_txt
        - from: hello_txt
      stepoutputs:
       - path: helloworld.txt
         into: helloworld_txt

## Parallel workflow

    name: hello_world_with_punctuation
    inputs:
     - paths:
        - hello.txt
          world.txt
       into: words
    outputs:
     - from: joinedwords_txt
    steps:
     - stepname: wrap_word_with_commas
       command: | 
         echo "," > {{ word_with_commas }}
         cat {{ words }} >> {{ word_with_commas }}
         echo "," > {{ word_with_commas }}
       environment:
         docker_image: ubuntu
       outputs:
        - into: word_with_commas
     - stepname: join_words
       # Here since array_handling is set to merge, words_with_commas is a list.
       # By default it renders as a space-separated list.
       command: cat {{ words_with_commas }} >> {{ joinedwords_txt }}
       environment:
         docker_image: ubuntu
       stepinputs:
        - from: words_with_commas
          array_handling: merge
       stepoutputs
        - into: joinedwords_txt

## Nested workflows [Work in progress]

Suppose the helloworld workflow is already defined:

    name: helloworld
    inputs:
     - path: /local/path/to/hello.txt
       into: hello_txt
     - path: /local/path/to/world.txt
       into: world_txt
    outputs:
     - from: helloworld_txt
    steps:
     - stepname: mergetext
     - command: cat {{ hello_txt }} {{ world_txt }} > {{ helloworld_txt }}
       environment:
         docker_image: ubuntu
       stepinputs:
        - from: hello_txt
        - from: world_txt
       stepoutputs:
        - into: helloworld_txt
          path: helloworld.txt

We can write a "fancy_hello_world" workflow that includes the workflow above:

    name: fancyhelloworld
    inputs:
     - path: /local/path/to/hello.txt
       into: hello_txt
     - path: /local/path/to/world.txt
       into: world_txt
    outputs:
     - from: helloworld_txt
    steps:
     - stepname: hellofancy
       command: "sed 's/hello/greetings and salutations/' {{ hello_txt }} > {{ salutations_txt }}"
       environment:
         docker_image: ubuntu
       stepinputs:
        - from: hello_txt
       stepoutputs:
        - into: salutations_txt
          path: salutations.txt
    - workflow: helloworld@fej892fj32of
      stepinputs:
       - from: salutations_txt
         into: hello_txt
       - from: helloworld_txt
         into: helloworld_txt
    outputs:
     - from: helloworld_txt

# Feedback
* Isaac: Allow users to reference files in Loom server by name, not just ID. Copy and Paste of ID's is error prone. 

Status: Incorporated into proposal

* Isaac: Allow filename to be used throughout workflow. 

Status: Allowed implicit input/output creation from a file name. Had to accommodate that "." in filenames do not fit well with our templates feature, so translated "." to "_" for creating channel_names from filenames, and "_" to "." for the reverse.

* Isaac: Eliminate the prefixes “constants”, “inputs”, and “outputs” from the template context. 

Status: Considering. It is harder but not impossible to infer outputs from the command if the reference doesn’t include the outputs prefix in “{{outputs.something}}. Also, there is a chance of collisions. We have keywords “index” and “array_length” as well. Properly warning or erring for collisions should be doable.

Update: Incorporated into proposal.

* Isaac: Don’t declare “type” explicitly for data objects or for inputs/outputs. 

Status: Incorporated into proposal.

* Isaac: Avoid using complicated template language for working with filename arrays during “merge” steps. 

Status: Default rendering of lists is now space-separated, and added the “separator” convenience function to handle most scenarios without loops or indexing.