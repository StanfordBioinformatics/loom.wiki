These are design notes for database representations of analysis description, analysis requests, and analysis records, along with related objects.

# Analysis description
## Requirements
* Analyses may contain 1 or more steps, without limit
* Steps are arranged in a DAG to define which steps can be run in parallel or must be serial
* Steps include a reproducible description of the runtime environment (e.g. a Docker container image id)
* Steps may have 0 or more inputs and one or more outputs
* Input/output data types: files are supported now. Others such as strings, numbers, booleans, arrays, and tuples may be added later
* Analysis description contains all information required for reproducibility, but excludes runtime instructions that do not change the results (e.g. RAM or other resource requests)
* Uniqueness of analysis description. i.e. if two requests describe the same analysis, in the sense that they have the same inputs, commands, and environments, they should point to the same database object. This lets us avoid running duplicate analyses
* Uniqueness of step description. i.e. even if an analysis is unique, it may contain steps that are duplicates from other analyses, and these should point to the same database object
* Platform agnostic. Analysis description should contain no information that would constrain the analysis to one particular platform for execution
* Analysis descriptions are represented as immutable objects, such that they cannot be duplicated in the database

## Design
An AnalysisDescription object will be made with Immutable Objects, as this guarantees that the same description cannot be duplicated, and even if data is transferred between two servers it will be recognized as identical and assigned the same Primary Key.

ImmutableObjects must be fully defined when they are first created. No later edits are allowed. You cannot, for example, create an AnalysisDescription and then add Steps to it. The Steps must exist first if the AnalysisDescription is to contain a pointer to the Steps. So our database schema has to provide for objects to be built from the inside out.

Here is the class diagram for a StepDefinition, which specifies the command to run, the environment, and ports for input and output, but does not have input data assigned.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/diagrams/Class_Diagram_StepDefinition.png)

An AnalysisDefinition assigns inputs to the ports of a StepDefinition, which completes the definition of analysis to be run for that step.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/diagrams/Class_Diagram_AnalysisDefinition.png)

However, an input DataObjects does not have to be a file. It can also be a FileRecipe, which is the set of instructions for generating a file by executing an Analysis and selecting the result from one of its OutputPorts. In this way, an AnalysisDefinition may describe an analysis that comprises may Steps.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/diagrams/Class_Diagram_FileRecipe.png)
