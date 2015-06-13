# User Stories

Here we document the use cases that XPPF should support.

#### Pipeline development
- U1.1. An pipeline developer wants to create a pipeline with serial and parallel steps.
- U1.2. An analyst wants to execute the same pipeline with different inputs.
- U1.3. An analyst wants to make slight modifications to an existing pipeline.
- U1.4. A biologist or clinician wants to create a pipeline using third-party analysis tools without writing code.
- U1.5. A pipeline developer wants to designate successive releases of a pipeline with a short, easily memorized version number for convenience in keeping track of pipeline revisions.
- U1.6. A pipeline developer wants to easily upgrade a pipeline to use current versions of third-party analysis tools, without having to rewrite the pipeline from scratch.

#### Pipeline portability across platforms
- U2.1. An analyst wants to repeat analysis that was previously done, but on a different platform. The original analysis was on one server, and the repeat analysis will be on an HPC cluster.
- U2.2. An analyst wants to repeat a previous pipeline run, but in the cloud (AWS/Google/Azure), using both cloud storage and cloud compute.
- U2.3. An analyst wants to run a pipeline locally but store the results in the cloud.
- U2.4. An organization wants to migrate its pipelines to a new platform and guarantee equivalent results. There should be minimal manual configuration of dependencies, and no need to edit the pipelines.
- U2.5. An analyst runs a pipeline to generate a result and is willing to share her results and her analysis records. Another analyst has access to a different XPPF server. This second analyst wishes to run downstream analysis on the original result while keeping a full record of the earlier analysis.
- U2.5.1 The first analysis was on Azure, the second on Google. The second analyst has access to Azure storage, and the analysis on GCP retrieves the data from Azure.
- U2.5.2 The first analysis was on Azure, the second on Google. The second analyst imports data from Azure to Google Storage, then runs the downstream analysis on data in Google Storage.


#### Reproducibility
- U3.1. The analyst wants to be sure that the pipeline gives consistent results, even if it is run on different platforms.
- U3.2. Several slightly modified versions of a pipeline exist, with similar names. An analyst wants to name the pipeline used for a particular analysis with an identifier that is globally unique, even on independent clusters or databases.
- U3.3. An analyst wants to repeat an analysis and verify that the input files exactly match those from the a previous analysis.

#### Traceability
- U4.1. An organization wants to maintain records of all analysis runs in a way that the analyses can be repeated to reproduce results.
- U4.2. An auditor wants to examine run records and verify that a set of inputs/outputs, pipelines, and applications matches those used in the original analysis.
- U4.3. An analyst has a results file that was produced using the pipeline framework but downloaded, and she is not sure of the origin. She wants a way to determine which analyses were performed to produce the file. For input files originally import into XPPF to generate the final result, she wishes to see details including the individual who imported the file and his notes describing the file origin.
- U4.4. An analyst needs to use a file of external origin (e.g. publicly available reference data) for an analysis, but an auditor will need to review the source of that file.
- U4.5. An analyst runs an analysis to generate an output file. Later he exports this file to a different XPPF server and a different cloud storage account. After the move, he want to query where the file came from. XPPF returns the analysis that generated the file, along with metadata about where it was generated, who requested it, and when it was generated.

#### Data access management
- U5.1. A system administrator wants to grant users access to the minimum needed set of privileges.
Developers can create applications and pipelines but cannot delete anything.
Analysts can execute pipelines but cannot delete anything.
Observers can view results but cannot delete or edit anything.
Users may be granted access to only to a certain set of results.
An organization wants to delegate the work of managing access permissions to a non-admin user.
- U5.2. An auditor wants to review who has accessed a particular data file and at what time.

#### Data security
- U6.1. A system administrator wants to ensure that all data are encrypted when written to disk or transmitted over a network.

#### Shareability
- U7.1. A researcher wants to share a pipeline associated with published data to be easily executed by other researchers. He wants to send the pipeline by email.

#### Non-redundancy of computation
- U8.1. A user submits an analysis that has been run before. XPPF returns the existing results to the user without triggering a re-run.
- U8.2. A user wishes to force a rerun, even though her analysis has been executed before.
- U8.3. Although XPPF has a record of results, it is unable to access the files because they have been removed or because access is restricted. XPPF regenerates the results.
- U8.4. A user submits an analysis with two steps, where the first step has been executed before but the second step is new. XPPF takes the existing results from step 1, executes the second step, and returns results.
- U8.5 The results exist in the database but are missing or cannot be accessed. XPPF flags the invalid results records and runs both sessions of the analysis.

#### Fault tolerance
- U9.1 A user submits an analysis with two sessions. The first executes successfully. The second fails when a worker crashes unexpectedly. XPPF restarts the second session and returns results to the user.