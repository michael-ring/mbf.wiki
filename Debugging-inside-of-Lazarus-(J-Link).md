To be able to debug from within Lazarus you need to use a debug Probe.

For this example we use Segger J-Link, a very affordable Debug Probe for Hobbists when bought as a standalone solution, but there is also a big number of boards available that either already bring an on-board J-Link debugger for free or can be re-flashed to be J-Link compatible.

J-Link can be flashed on nearly all Nucleo or Discovery boards from ST.com and is also available as a flash update for a huge number of NXP Boards.

Configuration inside of Lazarus is staightforward:

## First Step:
Open Lazarus Options and navigate to Debugger and activate the Debugger backend settings.

Now fill in the options as seen on this screenshot, most values can stay with their default values:

