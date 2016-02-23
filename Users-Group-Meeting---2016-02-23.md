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

    pip install virtualenv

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

## Workflows and files
A workflow is a pattern for analysis to be run. It may have multiple steps. Typically it has one or more inputs that must be assigned at runtime.

To see workflows currently and files currently available, use the command line client:

    loom show workflow
    loom show file

Currently 