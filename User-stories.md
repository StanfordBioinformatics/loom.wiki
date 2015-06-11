#### Pipeline development
- U1.1. An pipeline developer wants to create a pipeline with serial and parallel steps.
- U1.2. An analyst wants to execute the same pipeline with different inputs.
- U1.3. An analyst wants to make slight modifications to an existing pipeline.
- U1.4. A biologist or clinician wants to create a pipeline with using third-party analysis tools without writing code, just by editing a text file.
- U1.5. A pipeline developer wants to designate successive releases of an app with a short, easily memorized version number for convenience in keeping track of pipeline revisions.

#### Pipeline portability across platforms
- U2.1. An analyst wants to repeat analysis that was previously done, but on a different platform. The original analysis was on one server, and the repeat analysis will be on a cluster with SGE.
- U2.2. An analyst wants to repeat a previous pipeline run, but in the cloud (AWS/Google/Azure), using both cloud storage and cloud compute.
- U2.3. An analyst wants to run a pipeline locally but store the results in the cloud.
- U2.4. An organization wants to migrate its pipelines to a new platform and guarantee equivalent results. There should be minimal manual configuration of dependencies, and no need to edit the pipelines.

#### Reproducibility
- U3.1. The analyst wants to be sure that the pipeline gives consistent results, even if it is run on different platforms.
- U3.2. Several slightly modified versions of a pipeline exist, with similar names. An analyst wants to name the pipeline used for a particular analysis with an identifier that is globally unique, even on independent clusters or databases.
- U3.3. An analyst wants to repeat an analysis and verify that the input files exactly match those from the a previous analysis.
Traceability
- U4.1. An organization wants to maintain records of all analysis runs in a way that the analyses can be repeated to reproduce results.
- U4.2. An auditor wants to examine run records and verify that a set of inputs/outputs, pipelines, and applications matches those used in the original analysis.
- U4.3. An analyst has a results file that was produced using the pipeline framework but downloaded, and she is not sure of the origin. She wants a way to determine which analyses were performed to produce the file.
- U4.4. An analyst needs to use a file of external origin (e.g. publically available reference data) for an analysis, but an auditor will need to review the source of that file.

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
