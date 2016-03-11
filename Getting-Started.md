# Installation

Here we briefly go through the simplest kind of setup to run on your laptop. Moving your analysis isn't much more work, and you can find those details on the page about [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation). Also, we recommend using virtualenv to keep an isolated Python environment for Loom, and to do a personal installation that doesn't run as sudo. You can find those details on the [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation) page as well.

## Supported platforms
Currently Loom is tested on MacOS version 10.

## Prerequisites
* Docker
* Python 2.7-2.x
* pip

## Installation
    sudo pip install loomengine

## Running Loom
If all went well, you should be able to run loom and see it in your browser

    sudo loom server start
    # follow the prompts to initialize the database
    loom browser

