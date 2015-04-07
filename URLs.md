This is a description of all URLs, the methods they route to, and the expected action.

HTTP Verb | Path | View method | Used for
--------- | ---- | ----------- | --------
GET | /status | controls.views.status | Verify server is running
POST | /analyses | analysis.views.analysis.create | Create a new analysis
GET | /analyses | analysis.views.analysis.index | Show all analyses. Accepts param ?status=ready
UPDATE | /analyses/$id | analysis.views.analysis.update | Update analysis. (used to set status=done)
