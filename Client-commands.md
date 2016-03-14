# Loom command line client

To view a full listing of subcommands and options, run "loom -h" or "loom [subcommand] -h".

## Configuring the Loom server with default settings for running locally:

    loom config local

## Starting, stopping, and checking status of the server

    loom server start
    loom server stop
    loom server status

## Uploading a workflow without running

    loom upload workflow my_workflow.json # or yaml

## Uploading a file

    loom upload file my_file.txt

## Running a workflow

    loom run workflow_id

Here workflow_id may be a local path, a workflow name, a workflow ID, or an identifier in name@id format.

## Inspecting files, workflows, and runs on the server

    loom show files
    loom show workflows
    loom show runs

    loom show file file_name_or_id
    loom show workflow workflow_name_or_id
    loom show run run_name_or_id
