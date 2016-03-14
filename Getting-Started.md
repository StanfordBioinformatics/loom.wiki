# Getting started

Here we describe the simplest kind of setup for Loom. You will have:

* A Loom server running on your desktop
* A browser-based interface that you can use to browse workflows, runs, and results
* A command line client that you can use to control Loom from the terminal
* The ability to run tasks in your pipelines as local processes on your desktop

Moving your analysis to the cloud isn't much more work, and you can find those details on the [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation) page.

# Installation

Here we give a very brief guide of the installation process for local, private use. For more details about installing dependencies and working with virtualenv, and for other types of configuration, see the [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation) page.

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
    loom server start # Launch the Loom server. This runs locally on your desktop in the background.
    # When the terminal prompts you, type "yes" to initialize the database
    loom browser # Open Loom in your web browser

## Running a workflow

Here is a simple workflow that you use to get familiar with Loom. This workflow is called "hello_world". As an input, it takes one file that contains your version of "hello". In the first step, it writes the word "world" to a file. In the second step, it takes the workflow input file and joins it with the "world" file. The result is the output of the workflow.

To run this workflow:

1. Open a file called "hello_world.json", and copy and paste the text above into the file.

2. Create a file called "hello.txt" that cantains your version of saying "hello".

3. Upload and execute the workflow as follows:

    loom run hello_world.json

4. When prompted, enter the path to "hello.txt"

5. You will also be prompted to write a record of where this file came from. You might want to enter your name and a short description, or you can leave the field blank.

6. Check out the status of the run and results in the browser. To open the browser, type:

    loom browser

## Shutdown

To stop the Loom server, run this command:

    loom server stop

You can exit the virtual environment by closing the terminal, or like this:

    deactivate

## Uninstall

To remove Loom from your system, delete the virtualenv folder where Loom and its dependencies are installed. (Warning! If you are running with default local settings, this command will delete the Loom database.)

    rm -r loom-env/
