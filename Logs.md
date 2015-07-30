When using the default settings, XPPF will create the following logs, all with a log level of INFO:

* xppf/log/xppf_daemon.log
* xppf/log/xppf_django.log
* xppf/log/xppf_http_access.log
* xppf/log/xppf_http_error.log
* xppf/log/xppf_webserver.log

## xppf_webserver.log
This contains all log entries by the application, other than those logged by django.

## xppf_django.log
This contains log entries related to low-level application features

## xppf_http_access.log and xppf_http_error.log
These are logs from the http server

## xppf_daemon.log
The daemon runs alongside the webserver to drive and monitor task execution. This log is created by the daemon.