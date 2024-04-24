
Check out the code onto the diamond filesystem, somewhere like `/dls_sw/p38/software/blueapi/scratch` , which should have dodal, blueapi, ophyd_async AFAIK
Set up the scratch in your Helm deployment with that path
Restart your blueapi instance
As part of blueapi starting up, it installs any code in that directory
<https://diamondlightsource.slack.com/archives/D068M0PUX7B/p1711534521178029>
