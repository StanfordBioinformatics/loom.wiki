# User Stories

Here we document the use cases that XPPF should support.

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

# Requirements

Most of these follow from the above user stories, but other requirements can also be captured here.

#### Pipeline development
- R1.1. Ability to specify and execute complex workflows with serial and parallel steps (U1.1)
- R1.2. Ability to run a pipeline with various inputs without editing the pipeline itself (U1.2)
- R1.3. Ability to create or alter a pipeline using simple steps that a non-software developer can do when following instructions (U1.3, U1.4)
- R1.4. Applications can be given a name and version number. These are not globally unique, since someone on an independent system can specify the same name and version number, but the name and version number must be unique within one system. (In general an application should by the globally unique identifier, except the improved usability of a simple name is more important.) (U1.5)

#### Pipeline portability across platforms
- R2.1. It should be possible to run a pipeline on a new platform without any edits to the pipeline, only to the configuration object. (U2.1)
- R2.2. Local, cluster (SGE), and cloud (Amazon) platforms are supported for processing and storage. (U2.1, U2.2, U2.3)
- R2.3. Software dependency management must be automated such that installing XPPF on a new platform is simple and the likelihood of undetected errors that would cause discrepancies between results on different platforms is negligibly small (U2.4)

#### Reproducibility
- R3.1. An analysis run on different platforms produces equivalent results. (Only to the extent that underlying software tools and machine architecture produce equivalent results. Expected variation in results of stochastic analyses, and differences in floating point error, for example, are acceptable differences, and results may be considered equivalent though not identical.) (U3.1)
- R3.2. An pipeline has an identifier that is globally unique, even across independent installations of XPPF. (U3.2)
- R3.3. Input/output files and values have an identifier that is globally unique, even across independent installations of XPPF or different data volumes. (U3.3, U4.2)

#### Traceability
- R4.1. All analyses should be recorded in a database with sufficient detail to repeat the analysis. This includes the pipeline specification as well as records of input/output identifiers and locations in persistent storage. No user without admin access should be able to delete results. (U4.1, U4.2)
- R4.2. Globally unique identifiers for pipelines and input/output files and values are generated deterministically from the content, such that if the identifier is unknown, it can be regenerated. (U4.3)
- R4.3. The hashing function that generates the identifier should generate a string that is practically globally unique (probability of collision < 1e-9 after generating 1e9 ID’s). It should be secure against intentionally modifying content to create collisions (do not use MD5). (U4.3)
- R4.4. Data from an external source (e.g. publicly available reference data) can be imported for use as an analysis input. Metadata describing the file and its origin can be recorded at the time of import. (U4.4)

#### Data access management
- R5.1. Role-level and object-level access controls. (U5.1)
- R5.2. Developer role allows creating new applications and pipelines.
- R5.3. Analysis role allows executing pipelines.
- R5.4. Observer role allows read-only access to pipelines and results.
- R5.5. Manager role allows non-admin role management.
- R5.6. Only Admin role allows object deletion.
- R5.7. All instances of data viewing or downloading must be logged, including the identity of the viewer and the time of access. (U5.2)

#### Data security
- R6.1. Unless encryption is disabled in the configuration settings, data are always encrypted on persistent data volumes. (U6.1)
- R6.2. An encrypted protocol (HTTPS) is always used for data transmission over a network. (U6.1)

#### Shareability
- R7.1. All objects required to perform an analysis (pipelines, applications, identifiers for input/output files and values, and configuration) may be serialized and stored as text files. These can be imported and run on a new XPPF server. (U7.1)