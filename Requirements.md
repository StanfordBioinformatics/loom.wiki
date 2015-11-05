# Requirements

## Workflows
* A user can define custom workflows using a JSON or YAML structured document format
* Workflows can contain multiple steps
* Step inputs can be pre-existing files or the output of other steps
* Steps can be executed in parallel if all input dependencies are met and sufficient computational resources are available

## Compute platforms
* Workflows can be executed on a single server or on Google Cloud Platform without modification
* When running on Google Cloud, jobs may be distributed across many (~100) worker nodes
* The platform may be configured to write output files to a local disk or to Google Storage

## Repeatability
* Database records are created for every analysis run
* Analysis run records contain the environment (a docker image id), the command executed, and a hash of each input file

## Non-redundancy
* If a step has been previously executed with the same environment, command, and inputs, and if those results are available, the workflow can use those results without intervention by the user
* The user can also force a re-run even if results for all or part of a workflow already exist

## Results access
* Results files are represented in a way that they are browsable outside of the Loom platform by workflow name, step name, and time executed

## Logs
* Logs of stdin and stdout are maintained with results
* Step definitions (containing commands, docker image, and input file hashes) are written to a file and stored with results
* Loom system logs are saved to file
* All Loom system errors are logged

## Notifications
* Designated system administrators are notified for platform errors
* Designated users are notified for pipeline errors
* Designed users are notified for successful completion of workflows
