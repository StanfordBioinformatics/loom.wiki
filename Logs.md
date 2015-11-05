When using the default settings, XPPF will create the following logs, all with a log level of INFO:

* loom/log/xppf_daemon.log
* loom/log/xppf_django.log
* loom/log/xppf_http_access.log
* loom/log/xppf_http_error.log
* loom/log/xppf_webserver.log

## xppf_webserver.log
This contains all log entries by the application, other than those logged by django.

## xppf_django.log
This contains log entries related to low-level application features

## xppf_http_access.log and xppf_http_error.log
These are logs from the http server

## xppf_daemon.log
The daemon runs alongside the webserver to drive and monitor task execution. This log is created by the daemon.