# Installation

Here we briefly go through the simplest kind of setup to run on your laptop. Moving your analysis isn't much more work, and you can find those details on the page about [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation). You can more details on installing dependencies and working with virtualenv on the [installation](https://github.com/StanfordBioinformatics/loom/wiki/Installation) page as well.

## Supported platforms
Currently Loom is tested on Mac OS X. It is expected to run on most flavors of Linux but Windows is not yet supported.

## Prerequisites
* Docker
* Python 2.7-2.x
* pip
* virtualenv

## Installation
    virtualenv loom-env
    source loom-env/bin/activate
    pip install loomengine

## Running Loom
You should now be able to initialize loom, start the server, and see Loom in your browser.

    loom config local
    loom server start
    # follow the prompts to initialize the database
    loom browser

