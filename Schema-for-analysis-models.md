These are design notes for database representations of analysis definitions, analysis requests, analysis results, analysis runs, file locations and imports, and related objects. This page doesn't show every object attribute, but it lays out the overall structure of object relationships and explains why certain design decisions were made.

Note that all models here are implemented as subclasses of ImmutableModel and MutableModel. Immutability introduces some unique behaviors that have to be taken into account in our schema design (for example, 1-to-1 relationships are not possible, objects cannot be updated after creation, and ImmutableModels may only reference other ImmutableModels). For more on these classes, see the [README](https://github.com/StanfordBioinformatics/xppf/blob/master/server/immutable/README.md) for the immutable package.


# Analysis Definition
## Requirements
* Analyses may contain 1 or more steps, without limit
* Steps are arranged in a DAG to define which steps can be run in parallel or must be serial
* Steps include a reproducible definition of the run-time environment (e.g. a Docker container image id)
* Steps may have 0 or more inputs and one or more outputs
* Minimally, files must be supported for input/output data types. Other types such as file arrays, strings, numbers, booleans, other array types, and tuples are not required for this iteration
* An analysis definition contains all information required for reproducibility, but excludes run-time instructions that do not change the results (e.g. RAM or other resource requests)
* Uniqueness of analysis definition. i.e. if two requests describe the same analysis, in the sense that they have the same inputs, commands, and environments, they should point to the same database object. This lets us avoid running duplicate analyses
* Uniqueness of step definition. i.e. even if an analysis is unique, it may contain steps that are duplicates from other analyses, and these should point to the same database object
* Platform agnostic. Analysis definition should contain no information that would constrain the analysis to one particular platform for execution

## Design
An AnalysisDefinition object will extend ImmutableModel, as this guarantees that the same definition cannot be duplicated, and even if data is transferred between two servers it will be recognized as identical and assigned the same Primary Key. Since ImmutableModels can only contain other ImmutableModels, all objects referenced by AnalysisDefinition must also be Immutable.

Here is the class diagram for a StepTemplate, which specifies the command to run, the environment, and ports for input and output, but does not have input data assigned.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_StepTemplate.jpg)

An AnalysisDefinition assigns inputs to the ports of a StepTemplate, which completes the definition of analysis to be run for that step.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_AnalysisDefinition.jpg)

However, an input DataObject does not have to be a file. It can also be a FileRecipe, which is the set of instructions for generating a file by executing an Analysis and selecting the result from one of its OutputPorts. In this way, an AnalysisDefinition may describe an analysis that comprises many Steps.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_FileRecipe.jpg)

# Analysis Request
## Requirements
* An analysis request includes one or more analysis definitions
* Analysis request contains other information used at run-time which does not alter results, such as resource requests (RAM and cores).

## Design
The AnalysisRequest contains one or more AnalysisDefinitions. For each AnalysisDefinition, it contains 1 ResourceSet. Each AnalysisDefinition referenced by the AnalysisRequest may contain other AnalysisDefinitions as DataObjects linked via InputBindings. The AnalysisRequest contains 1 ResourceSet for each of the nested AnalysisDefinitions as well.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_AnalysisRequest.jpg)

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

With more complex workflows, the number of permutations grows, and complexity becomes unmanageable when you consider the possibility of running analyses with previous results as inputs.

This leaves us with the solution of recording a result only for each step and its file (not file recipe) inputs. We introduce the StepDefinition object, similar to AnalysisDefinition but accepting only Files as inputs, not FileRecipes. For this we introduce the StepDefinitionInputBinding, like InputBinding but allowing only File inputs. The StepResult object is much like a FileRecipe, but it links to the analysis and inputs for only a single step, and it links the resulting output file to the StepDefinition and OutputPort. Note that a StepDefinition will be linked by a separate StepResult for each file it produces.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_StepResult.jpg)

# Analysis Run
# Requirements
* It must be possible to track the state of an analysis task, for instance whether it has been sent to the job scheduler or whether it has been finished.
* An analysis run can be updated (cannot be immutable)
* An immutable record of the analysis run must be created once the run is completed
* Records of analysis performed should be at the granularity of single steps (StepDefinition) rather than multi-step analyses (AnalysisDefinition), for the reasons discussed above regarding AnalysisResults.

# Design
When processing begins for an AnalysisDefinition, a corresponding AnalysisRun object is created. AnalysisRun is mutable, and can have new StepRun objects assigned to it over time. A StepRun object is also mutable, and is created when execution begins for its corresponding StepDefinition.
 
When the execution of that step is complete, information is transferred from the mutable StepRun to an immutable StepRunRecord. At that point all the information in the StepRun is redundant, queries should rely on the StepRunRecord instead.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_StepRun.jpg)

Similarly, when all steps for a given AnalysisDefinition are complete, information in the mutable AnalysisRun is copied to an immutable AnalysisRunRecord.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_AnalysisRun.jpg)

# File Location
Files are immutable and hence unique, but they may have many locations, and those locations may change. In principle, the file can retrieved from whichever location is most convenient to optimize for cost, run-time, etc. Locations may or may not be accessible from other servers, but definitions should always be globally unique to avoid ambiguity. E.g. there is no "local file location" object. Instead, we define the host name.

Note: The Subclass behavior of mutable and immutable objects comes into play here. Since the class is not explicitly stated, it is important that subclasses have fields that are distinct from other subclasses, for deserialization performed during calls to create() or to update(). If two classes have identical fields, we can distinguish them by creating a field that identifies the class, e.g. {"google_storage": True, "bucket": "myBucket"} is distinguishable from {"s3": True, "bucket": "myBucket"}.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_FileLocation.jpg)

# File Import
File imports use a mutable object to track progress (FileImportRequest) and an immutable object to permanently record the event after completion (FileImportRecord) similar to steps and analyses. A FileImportRequest must create the file before it is uploaded, which necessitates running a hash on the file prior to upload. The FileImportRequest may specify a target FileLocation, and that location will be assigned to the File after upload is complete.

![](https://raw.githubusercontent.com/StanfordBioinformatics/xppf/master/doc/images/Class_Diagram_FileImport.jpg)

# Checklist for updating analysis or adding analysis models
* Edit the models in server/analyses/models.py
* Inherit from (MutableModel, NamedModel) or (ImmutableModel, NamedModel)
* Assign the single and plural lowercase name to the "_class_name" property. Used for URLs and messages
* To add to the rest interface, add the class to 'model_class' in server/analyses/urls.py
* Update doc examples if needed. doc/examples.helloworld/make_helloworld.py and helloworld.json
* Update analyses/test/test_models.py. Add test if needed
* Make sure all tests are passing with bin/run_all_tests, and fix any problems
* Update the wiki and design documents. Original diagrams are on genmymodel.com. Nathan Hammond and Isaac Liao have access

# On generating model graphs
Instructions for installing and using django-extensions Graph Models [are found here](http://django-extensions.readthedocs.org/en/latest/graph_models.html)
After installation, run the script in loom/utils/graph_model_plots.sh
