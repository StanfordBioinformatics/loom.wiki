When using the default settings, Loom will create the following logs, all with a log level of INFO:

* loom/log/loom_daemon.log
* loom/log/loom_django.log
* loom/log/loom_http_access.log
* loom/log/loom_http_error.log
* loom/log/loom_webserver.log

## loom_webserver.log
This contains all log entries by the application, other than those logged by django.

## loom_django.log
This contains log entries related to low-level application features

## loom_http_access.log and loom_http_error.log
These are logs from the http server

## loom_daemon.log
The daemon runs alongside the webserver to drive and monitor task execution. This log is created by the daemon.