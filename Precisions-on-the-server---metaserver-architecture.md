In order to restart the OSC server, it is wrapped into a meta-server, listening on another OSC port. (run `./server.py --help` to see how to change ports).

The way it wraps the inner server is currently implemented through a subprocess.

This metaserver currently handles only one OSC route :

* `/server/restart`
    * restarts the wrapped server
