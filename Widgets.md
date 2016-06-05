# Widgets

## Multiple Widgets

Some widgets support more than one drawing mode, you can add multiple instances of the same widget on the screen and configure them differently so each of them shows different layout/information. 
Some examples:
* Two radars, one with the UAV point of view, showing my landing spot, another one with my point of view (from home).
* Two (or more) battery widgets. One with mavlink data, others with a reading from analog pins.
* Two altitude meters (one with MSL, the second relative to home)

## Available Widgets (0.9.1)

* Altitude

* Artificial Horizon

* Battery

* Compass

* Console

* Flight Info

* GPS Info

* Home Info

* Radar

This widget displays a radar. It shows the takeoff spot with an arrow pointing to the launch direction and automatically changes scale depending on the distance from home. 
Available modes:
UAV POV - shows your take off spot with an edge pointing to launch direction
Pilot POV north up  - radar will always face North and will show the UAV flying around
Pilot POV launch direction up  - radar will face the launch direction and will show the UAV flying around. This mode is useful when you have a directional antenna and you want to keep the UAV always in front of you.
Waypoints, Pilot POV, north up

* RC CHannels

This widget displays the raw rc channels information and a nice horizontal moving bar with the current stick position.

* RSSI

* Speed

* Storm32Gimbal

* Throttle

* Variometer

* Video Levels

* Wind Info

This widget shows the direction of the wind relative to your UAV.
