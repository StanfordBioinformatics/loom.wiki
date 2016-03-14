# Getting started

Here we describe the simplest kind of setup for Loom. You will have:

* A Loom server running on your desktop
* A browser-based interface that you can use to browse workflows, runs, and results
* A command line client that you can use to control Loom from the terminal
* The ability to run tasks in your pipelines as local processes on your desktop

Moving your analysis to the cloud isn't much more work, and you can find those details on the [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation) page.

# Installation

Here we give a very brief guide of the installation process for local, private use. For other types of configuration, see the [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation) page.

## Supported platforms

Currently Loom is tested on Mac OS X, and it is expected to run on most flavors of Linux. Windows is not yet supported.

## Prerequisites

* Docker
* Python >= 2.7 < 3.x
* pip
* virtualenv

## Installation

    virtualenv loom-env
    source loom-env/bin/activate
    pip install loomengine

## Running Loom

You should now be able to initialize loom, start the server, and see Loom in your browser.

    loom config local # Configure Loom with the default local options
    loom server start # Launch the Loom server. This will run in the background on your desktop
    # When the terminal prompts you, type "yes" to initialize the database
    loom browser # Open Loom in your web browser

For more information about the command line client, use the "-h" option, or check out the [client commands](https://github.com/StanfordBioinformatics/loom/wiki/Client-commands) page.

## Running a workflow

Here is a simple workflow that you use to get familiar with Loom. This workflow is called "hello_world". As an input, it takes one file that contains your version of "hello". In the first step, it writes the word "world" to a file. In the second step, it takes the workflow input file and joins it with the "world" file, and that file is assigned as the workflow output.

```
---
  workflow_name: "hello_world"
  workflow_inputs: 
    - 
      type: "file"
      prompt: "Enter the 'hello' file"
      to_channel: "hello"
  workflow_outputs: 
    - 
      from_channel: "hello_world_out"
      output_name: "hello_world"
  steps: 
    - 
      step_name: "world_step"
      command: "echo ' world' > {{ world }}"
      environment: 
        docker_image: "ubuntu"
      resources: 
        cores: 1
        memory: "1GB"
      step_outputs: 
        - 
          from_path: "world.txt"
          to_channel: "world"
    - 
      step_name: "hello_world_step"
      command: "cat {{ hello }} {{ world }} > {{ hello_world_out }}"
      environment: 
        docker_image: "ubuntu"
      resources: 
        cores: 1
        memory: "1GB"
      step_inputs: 
        - 
          from_channel: "hello"
        - 
          from_channel: "world"
      step_outputs: 
        - 
          from_path: "hello_world.txt"
          to_channel: "hello_world_out"
```

You can find more about the workflow schema [here](https://github.com/StanfordBioinformatics/loom/wiki/Workflow-description-schema).

To run this workflow:

1. Open a file called "hello_world.yaml", and copy and paste the text above into the file. (JSON format is also ok.)

2. Create a file called "hello.txt" that contains the word "hello" or your own personalized of greeting.

3. Upload and execute the workflow as follows:

    loom run hello_world.json

4. When prompted, enter the path to "hello.txt"

5. You will also be prompted to write a record of where this file came from. You might want to enter your name and a short description, or you can leave the field blank.

6. Check out the status of the run and results in the browser. To open the browser, type:

    loom browser

## Reviewing results

Loom just did a bunch of things behind the scenes to run your "hello world" workflow. First, it uploaded the workflow and the input file. It recorded them in the database and attached any notes you provided about the file's provenance. Loom also broke the workflow into its individual steps and determined what order they should be run in based on the inputs and outputs. It executed the steps in order, running each in its designated Docker container and then uploading results to the server and registering them in the database.

Let's take a look through the artifacts this run created. If you want to see a list of workflows currently in your Loom server, type:

    loom show workflows

You should see something like this:

    Workflow: hello_world@51640ae9e56116475ca76fa0a524e3ceacf868fcc43ec8a72e19bcaa4935dc77

That identifier is a unique hash of the contents of your workflow, so even if you send this workflow to another Loom server it will have the same ID. You can refer a workflow by name, "hello_world", but that name may not be unique. You can also use the identifier 

    @51640ae9e56116475ca76fa0a524e3ceacf868fcc43ec8a72e19bcaa4935dc77

to make sure there is no chance of ambiguity. A good compromise on human readability and non-ambiguity is to use both, like this:
 
    hello_world@51640ae9e56116475ca76fa0a524e3ceacf868fcc43ec8a72e19bcaa4935dc77

Try checking a detailed view of just that workflow. Truncate the ID if you want. This works as long as you have enough letters to disambiguate with any other workflows.

    loom show workflow hello_world@51640ae --detail

Similarly, you can check out the "hello" file that you uploaded.

    loom show files

You should see the file you uploaded, in addition to results generated by running the workflow.

```
File: hello.txt@e2971d1d4c307551e4ac6dfe3801838ee2d9537f505c3df459d2e756927dc609
File: world.txt@3c4682c0cee8ae2a23328bd0f1885723acb614dcbc1f6a9be0cb9e23009b9756
File: hello_world.txt@46a00697dbafbd8bb3c210a242415039e7ad05608380e0b915ea4f7b928332ab
```

Finally, the workflow run is a separate type of object, representing an execution of your workflow on a specific set of inputs. Check out your workflow runs like this:

    loom show runs
    Run: hello_world@5cecbf69370542baa14225d9b4d6daff

Unlike files and workflows, runs are not identified by a hash of their contents. Rather, this identifier is a UUID that is randomly generated and is globally unique for all practical purposes.

If you want to download a file, use the "loom download" command. You can download a workflow similarly.

    loom download file hello_world.txt@46a0069

Mine final result contains this text:

```
hello
world
```

## Shutdown

To stop the Loom server, run this command:

    loom server stop

You can exit the virtual environment by closing the terminal, or like this:

    deactivate

## Uninstall

To remove Loom from your system, delete the virtualenv folder where Loom and its dependencies are installed. (Warning! If you are running with default local settings, this command will delete the Loom database.)

    rm -r loom-env/

You can also remove the working directory where Loom stored files and logs

    rm -r ~/working_dir
