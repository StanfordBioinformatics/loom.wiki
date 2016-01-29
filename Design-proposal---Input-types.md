# Background

In addition to File and FileArray input/output types, we need to be able to output data that can be used for control flow within Loom. The contents of a File cannot be easily accessed by the Loom server. Here we lay out a design for data objects that can be created by analysis steps and accessed by the Loom server for flow control decisions.

# User Stories

* A clinical workflow performs alignment, alignment QC, and variant calling. A pipeline developer wants to create a workflow step that gives a pass/fail grade to the QC results. If QC failed, he wants to exit without running variant calling.
* A pipeline is designed to run with either of two aligners. One of the pipeline inputs is a string representing the aligner name. The BWA aligner step only runs if this input string matches 'bwa'.
* One step generates a report. It does so from a template, substituting values from a dictionary. The pipeline developer would like to pass the values into this step in a JSON format. He would like to be able to browse the data from the user interface.
* A pipeline splits a fastq file into groups of n reads for parallelizing the workflow. A pipeline developer wants to make n an input value provided by the user at runtime.

# Passing data into and out of steps

The template engine provides a good mechanism for passing values into a step. For example, where one of the inputs is named "N_CORES", the user can write a command that passes this value to his script from the command line, e.g. "run_my_code.sh --cores {{ N_CORES }}".

Getting values out of a step is more difficult. We propose a magic file called "output.json", where the root level fields names are matched to output names for the step. For example, with stepoutputs named "PASS", "TiTv", "Data", the file output.json might contain the following: {"PASS": true, "TiTv": 2.17, "Data": {"SampleTable": [ ["ID", "gender", "age"], ["sample1", "m", 30], ["sample2", "f", 55] ], "nsamples": 2}}. The JSON data types must match the fields defined on the model, e.g. PASS = BooleanField, TiTv = FloatField, JSON = JSONField.

# Merging arrays

When the outputs of parallel step runs are merged into one run, data from all the steps should be available. This is similar to the way it works for files. 

Consider an example with two channels, "preprocessed_files" and "run_parameters", where we need to run a script that runs each file with its corresponding parameter. The command might look like this: {% for i in range(preprocessed_files.count) %} my_command {{ preprocessed_files[i] }} run_parameters[i] >> {{ all_output }}; {% endfor %}

