# Overview

Welcome! Thank you for participating. Your time and feedback a critical help to us in creating Loom, a free platform for portable, shareable, repeatable workflows.

You are welcome to check out anything you want in Loom, but we are providing this guide to walk you through new features where we are especially in need of focused feedback now.

* Loom workflow definitions
* Running workflows on a remote server

# Instructions

## Installation

_Administrator setup instructions can be found [here](https://github.com/StanfordBioinformatics/loom/wiki/Users-Group-Meeting-2016-03-25-Setup)._

### pip

To install loom, first make sure you have pip on your computer

    $ pip --version
    pip 7.0.1 from /Users/nhammond/repos/loom/env/lib/python2.7/site-packages (python 2.7)

If you do not have pip, you can follow the instructions here: https://pip.pypa.io/en/stable/installing/.

### virtualenv

It is also useful to have virtualenv, which lets you create an isolated python environment for a particular project or software package and its dependencies. However, virtualenv is option and you can install Loom without it.

To see if you have virtualenv:

    $ virtualenv --version
    14.0.0

If you need to install it, run:

    sudo pip install virtualenv

### gcloud

You can install gcloud with these steps. For more details, go [here](https://cloud.google.com/sdk/).

```
curl https://sdk.cloud.google.com | bash
# follow all prompts
exec -l $SHELL
gcloud init
gcloud auth login
```

### Storage access

Make sure you are added to the storage bucket that Loom is using. Ask Nathan or Isaac.

### Google login

Being logged into multiple google accounts in your browser can cause an error if you want to download files from the browser. To remedy this, log out of any Google accounts that do not have access to the storage bucket used for this demo.

### Installing Loom

Create your virtual environment for Loom (optional):

    virtualenv loomenv
    source loomenv/bin/activate

You should see "(loomenv)" in your prompt to indicate that the environment is loaded. You can exit with the "deactivate" command, and re-load by running "source loomenv/bin/activate." Any packages that you install while in this virtual environment will be saved under the "loomenv" directory.

Install loom using pip. This might take a few minutes to run:

    pip install loomengine

That's it! Now you should be ready to start using loom. Verify that loom is installed and the command line client is on your path:

```
$ loom -h
usage: loom [-h] {run,server,upload,download,show,config,browser,test} ...

positional arguments:
  {run,server,upload,download,show,config,browser,test}
                        select a subcommand
    run                 run a workflow
    server              manage the Loom server
    upload              upload files or other data to the Loom server
    download            download files or other data from the Loom server
    show                query and show data objects from the Loom server
    config              configure the Loom server
    browser             launch the Loom web browser
    test                run all unit tests

optional arguments:
  -h, --help            show this help message and exit
```

### Configuring Loom

The "loom config" command helps you configure loom for various environments. We are going to start with the default Google Cloud configuration and modify it to connect to a running Loom server:

Create the default configuration file like this:

    loom config gcloud

This creates the file ~/.loom/settings.json. Open and edit the file, and make the following changes, under the section "GOOGLE_CLOUD_CLIENT_SETTINGS":

```
"BUCKET_ID": "gbsc-gcp-project-scgs-dev-group",
"MASTER_URL_FOR_CLIENT": "http://146.148.57.19",
"PROJECT_ID": "gbsc-gcp-project-scgs-dev",
```

## Creating and running a Loom workflow

### Create a workflow

As a starting point, you can use the example workflow below. The YAML and JSON versions are the same -- use whichever format is more familiar to you.

This example uses an input file "hello.txt". It appends the text " world" and writes the result to the file "hello_world.txt".

_hello_world.json_

```
{
    "workflow_name": "hello_world",
    "workflow_inputs": [
	{
	    "type": "file",
	    "prompt": "Enter the 'hello' file",
	    "to_channel": "hello"
	}
    ],
    "workflow_outputs": [
	{
	    "from_channel": "hello_world_out",
	    "output_name": "hello_world"
	}
    ],
    "steps": [
        {
            "step_name": "world_step",
            "command": "echo world > {{ world }}",
            "environment": {
                "docker_image": "ubuntu"
            },
            "resources": {
                "cores": 1,
                "memory": "1GB"
            },
	    "step_outputs": [
		{
                    "from_path": "world.txt",
		    "to_channel": "world"
		}
            ]
        },
        {
            "step_name": "hello_world_step",
            "command": "cat {{ hello }} {{ world }} > {{ hello_world_out }}",
            "environment": {
                "docker_image": "ubuntu"
            },
	    "resources": {
                "cores": 1,
                "memory": "1GB"
            },
            "step_inputs": [
		{
		    "from_channel": "hello"
		},
                {
		    "from_channel": "world"
		}
            ],
            "step_outputs": [
		{
                    "from_path": "hello_world.txt",
		    "to_channel": "hello_world_out"
		}
            ]
        }
    ]
}
```

_hello_world.yaml_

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
      command: "echo world > {{ world }}"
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

### Running the workflow

Feel free to modify the example as much as you like and run different versions.

You will be sharing the server with other users, so it is a good idea to change the "workflow_name" to something unique to you.

Here are the basic steps (but feel free to improvise):

1. Create the workflow "hello_world.yaml" or "hello_world.json".
2. Change the "workflow_name" to something unique to you.
3. Create the input file "hello.txt", containing the text "hello" or something similar.
4. Use the loom client to run the workflow with your input file. The instructions are deliberately vague because there are a number of paths to complete this step. You can start with the help menu by typing "loom -h".
5. Follow the run progress in the browser. You can open the browser with "loom browser".
6. Use the "loom" client or the browser to download your results file.

## Cleanup

If you want to remove Loom for your system, you need to:
* Delete the virtualenv directory that you created (probably "loomenv"). If you did not use virtualenv, you will need to uninstall from python.
* Delete the settings directory ~/.loom

## Thank you!

Your participation is an enormous help. Please give us whatever feedback you have, design suggestions, questions, troubles, etc. Talk to Isaac or Nate, or send us an email.
