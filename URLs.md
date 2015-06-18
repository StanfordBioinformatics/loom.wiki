This is a description of all URLs, the methods they route to, and the expected action.

HTTP verb | URL | View | Description
----|----|----|----
GET  | /api/status | analyses.views.status | Verify server is running
GET | /api/analysis_requests | analyses.views.analysis_request.index | Show all analysis requests
POST | /api/analysis_requests | analyses.views.analysis_request.create | Create a new analysis request
GET | /api/analyses_requests/$id | analysis.views.analysis_request.show | Show analysis request

## curl examples

* curl http://localhost:8000/status
* curl -X POST -H "Content-type: application/json"|-d@pipeline_in_jsonformat.json http://localhost:8000/api/analysis_request