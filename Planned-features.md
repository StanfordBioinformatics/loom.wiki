#### Iterators

Case 1: We know a list of strings in advance (chr1, chr2, ...), and want a segment of the pipeline to run for each string before merging one output.

Case 2: We do not know the number of elements in the array prior to runtime. (e.g. split fastq into files with 25M reads)

Need to design language in the job specification. This is challenging because iteration can affect steps and files, which are listed separately.

(Complexity in the job description becomes less bad if we have a block diagram editor.)

Client-side iterators (for each in list of strings):
This handles the case of one or several steps repeated for a known list of values, such as a list of chromosome identifiers.

Server-side iterators (for each in unknown number of output files):
This handles the case of an unknown number of inputs, such as when dividing one input BAM file into a separate BAM for each read group, and performing one or more analysis steps on each of these BAMs.

#### Immutability

For objects that are a universal truth, not a representation of state or of data that does not affect analysis outcomes.

- Creating the same object twice does not create a duplicate.
- Loading an object, editing it, and saving it does not change the object. Rather it creates a new one.
- Loading a relation, editing it, and saving does not change either object. (Creates one new object, or creates a new related object as well?)
- Primary id of an object is a hash of its data content, and there are protections against the two getting out of sync.

More here: https://github.com/StanfordBioinformatics/xppf/blob/master/server/immutable/README.md

#### Front-end for creating and editing pipelines
Allows users to construct pipelines with or without scripting. 

- **Block diagram editor:**
Construct workflows through a graphical interface.

- **Python API for creating a pipeline:**
Much like https://bitbucket.org/StanfordGBSC/pipsqk

#### File management

There are several ways files can be declared:

1. pre-existing files that will be loaded
2. generated files that will be saved
3. output from one session, input to another
4. none of the above (used only within a session, never checked in.)
5. multiple of the above (e.g. save and transfer to another session)

XPPF should support handling files in the following scenarios:

- **Asynchronous file imports and analysis requests:**
Analyses that depend on pending file imports can be submitted, and will be executed once the file import is complete. This eliminates the need for a user to first upload a file, then submit the analysis request to process it at a later time.

- **File move operations:**
The path of a file may be changed without altering the file’s contents, or the ability to execute any of the analyses that depend on that file.

- **File Array objects in database and input schema:**
Not only files, but lists of files may be passed as inputs and outputs to transfer data between analysis steps. For example, a list of realigned BAM files, one for each read group, may be given as an input to a step that merges BAM files before a variant calling step.

- **File import operations handled by server**:
Rather than giving every user direct access to the storage account, and requiring them to specify the file path (which may change) in the Analysis Request, we have the server handle file imports and track file location.

- **File links between sessions:**
Files will need to be transferred between sessions to run analyses with multiple sessions.

- **Storage support for Google, Azure**:
Both will be supported, and other options may be implemented in the future.

#### Distributed computing
Will require the following components:

- **Worker Manager:**
The Worker Manager starts a worker, and later restarts it if it does not receive an “alive” signal. In the absence of positive status signals from a worker, the server assumes it has died, kills its process, and restarts so that the analysis can proceed without requiring manual intervention.

- **Workers:**
The worker is designed to pull a ready job from the server and perform the specified analysis, while sending its status to the server at regular intervals to indicate that it is continuing to run and has not failed. In this iteration, workers are deployed as separate processes on a single VM, but they are designed with an eye toward allowing deployment on separate VMs in the future. Each worker executes one Session at a time, and many workers may run in parallel.

- **Job queue:**
A queue is populated with sessions that are ready to run (all prerequisites are met), so that workers can pull jobs from this queue.

- **Elastic scaling of worker pool**
To handle bursty workloads cost-effectively.

#### Databases
Will need to store information about the following:

- **Results:** In the proof of concept implementation, results are not tracked. Here we extend the database to register results so that they can be retrieved at a later date, and so that the origin of any given results file can be determined from database records. 

- **Analysis runs:** The same analysis may be requested more than once, and may be executed more than once. Therefore the earlier simplistic approach of representing each Analysis request received as a unique object needs to be amended.

- **Ordering of pipeline steps:** In the POC phase we simply ran the steps in serial in the order they were listed. Here we implement a DAG to represent the order-of-execution dependencies between steps.

- **In-progress jobs:** Tracking job execution status is prerequisite to breaking analyses into separate sessions that can be distributed over multiple workers for parallelization.

- **Workers and their status:** Occasionally failures occur, and the system must be capable of detecting and resolving these failures or else regular manual intervention will be required to keep the system running. The database is designed to track each worker and its behavior over time, to detect when a given worker has failed in order to trigger a restart of that worker.

- **Analysis records as a JSON document store (MongoDB):**

    Advantages:
    - No database migrations. Reduced complexity/effort, and reduced risk of corrupting old records

    Caution:
    - Other packages (auth, celery) use standard django ORM. Need to verify that this is compatible with MongoDB
    - Need to dockerize the MongoDB server to make this portable

#### Other features under discussion:
- Authentication
- Key management (SSL and data encryption)
- Support for separate development, staging, and production environments
- User roles and access permissions
- Input file validation
- Logging
- Multi-server support (data transfers, shared results)
- Portable (dockerized) deployment of server
- Caching of input files by workers