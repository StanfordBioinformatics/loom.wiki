#Managing the server
##Starting and stopping the server
To launch the server with default settings:

    bin/xppfserver start

To stop the server:

    bin/xppfserver stop

To check the server status:

    bin/xppfserver status

##Managing settings
To apply custom settings

    bin/xppfserver start --settings settingsfile.json

To save the current settings as default:

    bin/xppfserver savesettings

This will create a file in ~/.xppf/settings.json. The server will default to these settings if the file exists, and if the --settings flag is not used.

To clear the saved default settings:

    bin/xppfserver clearsettings

This will delete the settings file from ~/.xppf

#Running jobs
To submit a pipeline run request, where the pipeline and its elements are contained in 1 or more json files:

    bin/xppfrun input1.json input2.json
