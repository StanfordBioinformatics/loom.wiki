# Workflow schema components

## Workflow

* workflow_name: string
* workflow_inputs: list of WorkflowInputs
* workflow_outputs: list of WorkflowOutputs
* steps: list of Steps

## WorkflowInput
A WorkflowInput may be of type DefiniteWorkflowInput or IndefiniteWorkflowInput

### Definite input
A definite input specifies an input by identifier. It is not meant to be specified by the user.

* type: string ("file", "file_array", "string", "string_array", "boolean", "boolean_array", "integer", "integer_array")
* value: type depends on the value of _type_. string, boolean, integer, or list.
* into: string

### Indefinite input
An indefinite input requires the user to select an input at run time.

* type: string ("file", "file_array", )
* prompt: string
* into: string

## WorkflowOutput

* from: string

## Step

* step_name: string
* command: string
* environment: RequestedEnvironment
* resources: RequestedResourceSet
* step_outputs: list of StepOutputs
* step_inputs: list of StepInputs

## RequestedEnvironment

The only type of environment currently implemented is a Docker environment. It has this format:

* docker_image: string

## RequestedResourceSet

* cores: integer
* memory: string
* disk_space: string

## StepInput

* from

## StepOutput

* from_path
* to
