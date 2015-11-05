Launching a local server through "bin/loomserver start" will run the server in the background. For debugging it is useful to run the server in the foreground in one terminal so that developers can interact with the debugger.

In one terminal, launch the server:

    master/manage.py runserver

If you want it to accept connections from outside of localhost, on port 8000:

    master/manage.py runserver 0.0.0.0:8000

In a separate terminal, send requests to the server, e.g. with curl or the loom client

    bin/loomrun myjob.json

Now when the server encounters "pdb.set_trace()" commands, it will bring up the debugger in the terminal where the server is running.