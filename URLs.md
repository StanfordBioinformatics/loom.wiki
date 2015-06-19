This is a description of all URLs, the methods they route to, and the expected action.

## System URLs

HTTP verb | URL | View | Description
----|----|----|----
GET  | /api/status | analyses.views.status | Verify server is running

## REST URLs
### Immutable models
For each model, a URL exists for create, show, and index, following the same pattern as illustrated here with the AnalysisReqeust model: 

HTTP verb | URL | View | Description
----|----|----|----
GET | /api/analysis_requests | analyses.views.analysis_request.index | Show all analysis requests
POST | /api/analysis_requests | analyses.views.analysis_request.create | Create a new analysis request
GET | /api/analyses_requests/$id | analysis.views.analysis_request.show | Show analysis request

### Mutable models
Mutable models have the methods shown above, plus an update method, as shown here for FileLocation. Attempting to update an immutable model will return an error code.

HTTP verb | URL | View | Description
----|----|----|----
GET | /api/file_locations | analyses.views.index | Show all file locations
POST | /api/file_locations | analyses.views.create | Create a new file location
GET | /api/file_locations/$id | analysis.views.show | Show file location
POST | /api/file_locations/$id | analysis.views.show | Update file location

## curl examples

* curl http://localhost:8000/status
* curl -X POST -H "Content-type: application/json" -d@../doc/examples/helloworld/helloworld.json http://127.0.0.1:8000/api/analysis_requests
* curl -X POST -H "Content-type: application/json" -d '{"hash_function":"md5","hash_value":"b1946ac92492d2347c6235b4d2611184"}' http://127.0.0.1:8000/api/files