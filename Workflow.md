##### Data ingestion
- Drive received with encrypted genome
- Attach USB drive to upload server.
- Execute submission script
    - Copy and decrypt genome to file server (encrypted volume)
    - Submit analysis request to XPPF

##### Analysis
- XPPF master maintains queue of jobs that are ready for execution
    - Obtain resource from blob
    - Analysis step
    - Save resource to blob
- XPPF master submits job to resource manager
- Resource manager executes job on worker
- XPPF master polls for job status from resource manager, updates job queue
- Workers
    - Each job executed is a single command, in a specific docker image

##### Data export
- Results exported to third party analysis platform via HTTPS
