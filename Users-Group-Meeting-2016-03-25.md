# Overview

Welcome! Thank you for participating. Your time and feedback a critical help to us in creating Loom, a free platform for portable, shareable, repeatable workflows.

You are welcome to check out anything you want in Loom, but we are providing this guide to walk you through new features where we are especially in need of focused feedback now.

* Loom workflow definitions
* Running workflows on a remote server

# Instructions
_Administrator setup instructions can be found [here](https://github.com/StanfordBioinformatics/loom/wiki/Users-Group-Meeting-2016-03-25-Setup)._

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

The "loom config" command helps you configure loom for various environments. We are going to start with the default Google Cloud configuration and modify it to connect to a running Loom server:

Create the default configuration file like this:

    loom config gcloud

This creates the file ~/.loom/settings.json. Open and edit the file, and make the following changes, under the section "GOOGLE_CLOUD_CLIENT_SETTINGS":

"BUCKET_ID": "gbsc-gcp-project-scgs-dev-group",
"MASTER_URL_FOR_CLIENT": "http://?.?.?.?",
"PROJECT_ID": "gbsc-gcp-project-scgs-dev",

