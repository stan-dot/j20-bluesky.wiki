BlueAPI
=======
Created Wednesday 13 December 2023

Githib page for BlueAPI
<https://diamondlightsource.github.io/blueapi/main/index.html>


### Install BlueAPI by using Pip

Make sure using python3 :
``module load python``

Create virtual environment using pip on /scratch :
``python3 -m venv /scratch/bluesky/blueapi``
	
Activate the environment :
``source /path/to/venv/bin/activate``

Install BlueAPI and all the dependencies using pip :
 ``python3 -m pip install blueapi``
	
'blueapi' command should now be on the path


### Start the BlueAPI worker service

Start the 'worker' :
``blueapi serve``

Star the worker using a custom yaml file to configure it 
``blueapi --config path/to/file serve``
	

Yaml file specifies list of packages containing plans (must be on python path) to be imorted to BlueAPI
Imported plans should specify the input parameters, often just dictionary of key-value pairs


### Run some simple plans

Run directly from bash console (make sure that using virtual environment where blueapi was installed, so that blueapi command is available).

Run the 'sleep' plan :
``blueapi controller run sleep '{"time": 5.0}``'

Run the 'count' plan :
``blueapi controller run count '{"detectors": ["current_det", "image_det"]}``'
``blueapi controller run count '{"detectors" : ["current_det", "sample_temperature"]}``'

Move some motors using 'move' plan (wrapper for bluesky_stubs.mv) :
``blueapi controller run move '{"moves" : {"x":1}}``'
``blueapi controller run move '{"moves" : {"x":10, "y":12.2}}``'


### Run from GDA

'Bluesky handler' jython file (``uk.ac.gda.core/scripts/gdascripts/blueskyHandler.py)`` has several functions for running and introspecting the bluesky worker.
Jython commands :

	run_plan(name, kwargs)
	get_plans()
	get_devices()
	abort_plan()    


#### Configuration yaml file

Can specify a yaml file to use when starting, blueapi, using --config option. This contains useful settings (e.g. host, port settings for stomp, api, which modules to include in namespace) :
Startup file ``startup_i20_1.yaml`` for running blueapi on i20-1-control and using blueapi from workstation (adapted from config/defaults.yaml in bluesky source code) :

```
	env:
	  sources:
	    - kind: deviceFunctions
	      module: blueapi.startup.example_devices
	    - kind: planFunctions
	      module: blueapi.startup.example_plans
	    - kind: planFunctions
	      module: dls_bluesky_core.plans
	    - kind: planFunctions
	      module: dls_bluesky_core.stubs
	stomp:
	  host: i20-1-control
	  port: 61613
	logging:
	  level: "INFO"
	api:
	  host: i20-1-control
	  port: 8001
```
**host** is set to **i20-1-control** for stomp and (rest) API;  API **port** set to **8001** to avoid conflict with GDA's default debug port. This file is passed to blueapi when starting/using the service : 
Startup on control machine : 
``blueapi --config startup_i20_1.yaml serve``
	
Example usage from workstation : 
``blueapi --config startup_i20_1.yaml controller devices``
 
### Notes

##### ActiveMq needs to be running.
If 'blueapi serve' fails and there is a message like : 

``WARNING:stomp.py:could not connect to host localhost, port 61613``
	
then probably activemq is not running, or maybe it is running but stomp is not configured to run on port 61613. Port configuration settings are in /dls_sw/apps/activemq/beamline-control/configuration-live/activemq.xml or /dls_sw/apps/activemq/beamline-control/configuration-dummy/activemq.xml.

##### GDA server needs to not be using port 8000 for debugging.
If blueapi startup fails with a big stack trace preceeded by the following message :

``ERROR:    [Errno 98] error while attempting to bind on address ('::1', 8000, 0, 0): address already in use``
	
Then port 8000 is unanavailable - probably because GDA server has been started in 'debug' mode and is using port 8000. Test this is the cause by stopping GDA and trying to restart blueap. (port 8000 is used for the 'unicorn' web server?).
Server debug port is 'hardwired' in bash script ``gda-core.git/core-config/bin/gda_server_target_launch.sh`` but can be easily changed if needed. 