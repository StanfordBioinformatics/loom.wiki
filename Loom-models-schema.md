#Overview

This is a description of database models for Loom models including workflows, runs, and results. Here we lay out the structure of object relationships and explains why certain design decisions were made.

All models here are implemented as subclasses of ImmutableModel and InstanceModel from the universalmodels package. Immutability introduces some behaviors that have to be taken into account in our schema design. For example, 1-to-1 relationships are not allowed, objects cannot be updated after creation, and ImmutableModels may only reference other ImmutableModels. InstanceModels do not have these restrictions, but must follow a strict parent-child hierarchy that prevents circular relations. For more on these classes, see the [universalmodels README](https://github.com/StanfordBioinformatics/loom/blob/development/loom/master/universalmodels/README.md).

# Workflow
A workflow is the object created by a user to define a workflow and request that it be run. 

## Requirements
* Workflow may contain 1 or more Steps
* Steps are arranged in a DAG to define dependencies that determine serial or parallel execution
* Steps include a specification for a reproducible run-time environment (e.g. a Docker container image id). The Step itself may specify something non-reproducible, like a Dockerhub repo name. At runtime, details needed to ensure reproducibility of reruns is recorded on the StepDefinition (below)
* Steps may have 0 or more inputs and 0 or more outputs
* Input/output data types include files and file arrays. Other types such as strings, integers, and booleans are not yet implemented.
* Platform agnostic. The Workflow should contain no information that would constrain the analysis to one particular platform for execution
* Reproducibility - A workflow per se is not necessarily reproducible, since it can reference resource names that change over time (e.g. a docker repo with a tag). However, in all such instances, the exact ID of the resource will be captured at runtime and recorded to ensure that the analysis is reproducible. Also, it should be possible but not required for the user to write a workflow in a way that uniquely specifies those resources, e.g. including a docker image ID along with a repo and tag. 

![](https://storage.googleapis.com/gbsc-gcp-project-scgs-dev-public/loom-public/workflows.png)

# StepDefinition
A StepDefinition describes a unit of reproducible analysis, including inputs and commands. A StepDefinition includes some runtime environment specifications, but only those that will affect results (e.g. a StepDefinition includes a docker image, but not RAM requirements).

## Requirements
*  Contains all information required for reproducibility, but excludes run-time instructions that do not change the results (e.g. RAM or other resource requests)
* Uniqueness of StepDefinition. i.e. if two workflows each contain a StepDefinition that describes the same analysis, in the sense the StepDefinitions have the same inputs, commands, and environments, they should point to the same database object. This lets us avoid running duplicate analyses.
## Design
A StepDefinition object will extend ImmutableModel. This guarantees that the same definition cannot be duplicated, and even if data is transferred between two servers it will be recognized as identical and assigned the same Primary Key. Since ImmutableModels can only contain other ImmutableModels, all objects referenced by AnalysisDefinition must also be Immutable.

Here is the class diagram for a StepDefinition, which specifies the command to run, the environment, ports for input and output, and input data.

![](https://storage.googleapis.com/gbsc-gcp-project-scgs-dev-public/loom-public/stepdefinitions.png)

# DataObject
A DataObject is anything that can be used as an input or produced as an output.
# Requirements
* DataObjects extend ImmutableModel. This allows us to avoid using storage for multiple instances of identical content, and allows StepDefinitions (which contain input DataObjects) to be Immutable.
* Files preserve a record of their name, so that it can be used by default if the workflow does not specify override the filename.
* However, FileContents are defined separate from the name to avoid storage duplication of identical material.
* Files can be grouped into arrays
* Other data types are under consideration for DataObjects -- String, Boolean, Integer, and/or JSON

![](https://storage.googleapis.com/gbsc-gcp-project-scgs-dev-public/loom-public/dataobjects.png)

# StepRuns and StepResults
# Requirements
* StepRuns must be updated to reflect state changes during an analysis run and any data required to manage execution, e.g. whether a StepRun has been sent to the job scheduler, whether it has finished, and where the executing process is located.
* There is one StepRun per StepDefinition (but possibly many per step, if the step is parallel.
* StepResults relate output DataObjects to the StepRun that produced them.

![](https://storage.googleapis.com/gbsc-gcp-project-scgs-dev-public/loom-public/stepruns.png)

# Generating model graphs
The graphs above can be regenerated with the script loom/utils/graph_model_plots.sh

You must first install django-extensions Graph Models and its dependencies. Instructions [are found here](http://django-extensions.readthedocs.org/en/latest/graph_models.html)

