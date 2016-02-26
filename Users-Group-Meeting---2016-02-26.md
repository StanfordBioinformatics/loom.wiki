# Overview

Welcome! Thank you for participating. Your time and feedback a critical help to us in creating Loom, a free platform for portable, shareable, repeatable workflows.

You are welcome to check out anything you want in Loom, but we are providing this guide to walk you through new features where we are especially in need of focused feedback now.

* Loom Installation
    * Now in pip!
* The Loom command line client
    * Configure and start the loom server locally on your laptop
    * Upload and download workflows
    * Upload and download files
    * Submit workflow runs
    * Look at workflows, files, and workflow runs from the command line
    * Launch the browser
* The Loom browser
    * Look at workflows, files, and workflow runs in a graphical interface

# Instructions

These instructions are a starting point. You are encouraged to take the guided walk-through presented here, and then play around with Loom in your own way.

## Installation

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

### Installing Loom

Create your virtual environment for Loom (optional):

    virtualenv loomenv
    source loomenv/bin/activate

You should see "(loomenv)" in your prompt to indicate that the environment is loaded. You can exit with the "deactivate" command, and re-load by running "source loomenv/bin/activate." Any packages that you install while in this virtual environment will be saved under the "loomenv" directory.

Install loom using pip. This might take a few minutes to run:

    pip install loomengine

That's it! Now you should be ready to start using loom. Verify that loom is installed and the command line client is on your path:

    $ loom -h
    usage: loom [-h] {run,server,upload,config,test} ...
    
    positional arguments:
      {run,server,upload,config,test}
                            select a subcommand
        run                 run a pipeline
        server              manage the Loom server
        upload              register and upload files to the Loom server
        browser             launch the Loom web browser
        config              configure the Loom server
        test                run all unit tests
    
    optional arguments:
      -h, --help            show this help message and exit

## Configuring Loom

The "loom config" command helps you configure loom for various environments. For today, set up loom to run on your own computer with this command:

    loom config local

This will create a settings file in ~/.loom/settings.json

## Starting and stopping the server

To start the Loom server, run this command:

    loom server start

You can verify that the server is running using the status subcommand:

    loom server status

This command will stop the server:

    loom server stop

## Workflows, files, and runs

A workflow is a pattern for analysis to be run. It may have multiple steps. Typically it has one or more inputs that must be assigned at runtime. A workflow run is created by pairing a workflow with selected inputs (typically files) and requesting a run (more details below).

To see workflows, files, and runs currently known to the loom server, use the command line client's show command:

    loom show workflow
    loom show file
    loom show run

You shouldn't see any results now, but check again after uploading data to the server.

Try uploading some material from the "hello world" example. This includes the workflow "hello_world.json", and the input file "hello.txt". You can find those files on the Loom repository on github.
* https://raw.githubusercontent.com/StanfordBioinformatics/loom/development/doc/examples/hello_world/hello.txt
* https://raw.githubusercontent.com/StanfordBioinformatics/loom/development/doc/examples/hello_world/hello_world.json

Upload to the loom server with these commands:

    loom upload workflow hello_world.json
    loom upload file hello.txt

## Data Source Records

When you upload a file, Loom will want to know where it came from. You should see a prompt asking for a text description of exact data source. This information helps with traceability and reproducibility of results. For testing purposes, though, you are free to leave this information blank.

## Identifiers

Notice that both the workflow and the data file have both a name and a hash, i.e.:

* hello.txt@e2971d1d4c307551e4ac6dfe3801838ee2d9537f505c3df459d2e756927dc609
* hello_world@72b4d4a33551a6651149e6ceb23feabc572e2466573b5f950a948f44de8d7e25

The value before the "@" symbol is a human-readable name, coming from the file name or the workflow name. The value after the "@" symbol is a unique identifier. For workflows and files, the identifier is a hash of contents and therefore universal. You will see the same result if you upload the same data to a loom server on any other system. For workflow run, the unique identifier is a UUID generated at the time the object was created, so this is universally unique for your particular instance of submitting that workflow run at that time. On a different system or at a different time the identifier will be unique and different.

When referring to an object, you can use any of these formats:
* name
* ID
* @ID
* name@ID

You can also truncate the ID in any of these forms, as long as you use enough characters to differentiate the ID from any other objects of the same type in your Loom server.

## Running a workflow

Use the "loom run" command to run a workflow.

Try running the workflow you uploaded earlier:

    loom run hello_world@72b4d4a335

Loom will prompt you for the input called "hello".

    "hello_input": "Enter the 'hello' file"
    This input is required. Enter a file path or data identifier.
    > 

Enter the ID for "hello.txt":

    > hello.txt@e2971d1d4

## Browser

Launch the browser with this command:

    loom browser

In the browser, you should be able to see the workflow and the file you just uploaded.

## Other things to try

* Play around with the client to see if there are any methods or options not discussed above. 
* Try running a workflow by giving a path instead of an ID. 
* Try specifying the input as a local path instead of an ID when running a workflow. 
* Try uploading a file and a workflow after altering the contents, so that they are distinct but have the same name.
* Try uploading a file or workflow whose contents match what is already on the server, but using a different name.

## Cleanup

If you want to remove Loom for your system, you need to:
* Delete the virtualenv directory that you created. If you did not use virtualenv, you will need to uninstall from python.
* Delete the settings directory ~/.loom

## Thank you!

Your participation is an enormous help. Please give us whatever feedback you have, design suggestions, questions, troubles, etc. Talk to Isaac or Nate, or send us an email.