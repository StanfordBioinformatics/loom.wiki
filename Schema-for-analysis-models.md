These are design notes for database representations of analysis definition, analysis requests, analysis results, analysis runs, and related objects.

# Analysis Definition
## Requirements
* Analyses may contain 1 or more steps, without limit
* Steps are arranged in a DAG to define which steps can be run in parallel or must be serial
* Steps include a reproducible definition of the runtime environment (e.g. a Docker container image id)
* Steps may have 0 or more inputs and one or more outputs
* Input/output data types: files are supported now. Others such as strings, numbers, booleans, arrays, and tuples may be added later
* An analysis definition contains all information required for reproducibility, but excludes runtime instructions that do not change the results (e.g. RAM or other resource requests)
* Uniqueness of analysis definition. i.e. if two requests describe the same analysis, in the sense that they have the same inputs, commands, and environments, they should point to the same database object. This lets us avoid running duplicate analyses
* Uniqueness of step definition. i.e. even if an analysis is unique, it may contain steps that are duplicates from other analyses, and these should point to the same database object
* Platform agnostic. Analysis definition should contain no information that would constrain the analysis to one particular platform for execution
* Analysis definitions are represented as immutable objects, such that they cannot be duplicated in the database

## Design
An AnalysisDescription object will extend ImmutableModel, as this guarantees that the same description cannot be duplicated, and even if data is transferred between two servers it will be recognized as identical and assigned the same Primary Key. Since ImmutableModels can only contain other ImmutableModels, all objects referenced by AnalysisDescription must also be Immutable.

Here is the class diagram for a StepDefinition, which specifies the command to run, the environment, and ports for input and output, but does not have input data assigned.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/diagrams/Class_Diagram_StepDefinition.png)

An AnalysisDefinition assigns inputs to the ports of a StepDefinition, which completes the definition of analysis to be run for that step.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/diagrams/Class_Diagram_AnalysisDefinition.png)

However, an input DataObjects does not have to be a file. It can also be a FileRecipe, which is the set of instructions for generating a file by executing an Analysis and selecting the result from one of its OutputPorts. In this way, an AnalysisDefinition may describe an analysis that comprises may Steps.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/diagrams/Class_Diagram_FileRecipe.png)

# Analysis Request
## Requirements
* An analysis request includes one or more analysis definitions
* Analysis request contains other information used at run-time which does not alter results, such as resource requests (RAM and cores).

## Design
The AnalysisRequest contains one or more AnalysisDefinitions. For each AnalysisDefinition, it contains 1 ResourceSet. Each AnalysisDefinition referenced by the AnalysisRequest may contain other AnalysisDefinitions as DataObjects linked via InputBindings. The AnalysisRequest contains 1 ResourceSet for each of the nested AnalysisDefinitions as well.

# Analysis Result
## Requirements
* Results for a given analysis request can be reported back to the requester
* Results for any given analysis step can be re-used, should the same analysis be requested at a later time
* It should be possible to recover the complete history of every results file, such that the same analysis that originally produced it can be rerun

## Design
At first glance, it is tempting to link each FileRecipe with the File produced from that analysis run. However, this is problematic because when a FileRecipe points to an AnalysisDefinition with many nested steps, many combinations of FileRecipes can express the same analysis. For example, given these analysis steps:

    file1 + analysis1 => file2
    file2 + analysis2 => file3

There are two recipes for file 3:

    file3 = file2 + analysis2
    file3 = file1 + (analysis1 + analysis2)

With more complex workflows, the number of permutations grows, and complexity becomes unmanageable when you consider the possibility of running further analyses later on this results.

This leaves us with the solution of recording a result only for each step and its file (not file recipe) inputs. We also introduce the AnalysisRunInputBinding which is like the InputBinding introduced earlier except it links only to Files, not to FileRecipes.

# Analysis Run
# Requirements
* It must be possible to track the state of an analysis task, for instance whether it has been sent to the job scheduler or whether it has been finished.
* An analysis run can be updated (cannot be immutable)
* An immutable record of the analysis run must be created once the run is completed
* An analysis run should only contain the analysis for a single step, for reasons similar to the discussion under AnalysisResult

# Design
An AnalysisRun object is created once processing begins for a particular analysis step. AnalysisRun is mutable. When analysis finishes, information is transferred to an AnalysisRunRecord, which is immutable. At that point all the information in the AnalysisRun is redundant, and it will not be referenced again.

# File Location
# File Import
