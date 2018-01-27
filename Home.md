# Welcome to the Space-Engineers-Exploration-Ship-Scan-mod wiki!

Note, that the Wiki documentation is new, and will be expanded upon progressively.<br/>
Also, this wiki can currently be updated by anyone.<br/>



***

The "Random Encounters" mode features ship that can be quite hard to find.

The scan will use the largest working antenna on your ship or station, and look for any derelicts within range of your Radio Antenna.<br/>
That is, ships and stations that are unpowered AND unowned.<br/>
Unpowered means no active reactors. Solar panels are not considered as they cannot be turned off.<br/>

Powered ships will be ignored.<br/>
Any ships with cubes that are owned will be ignored.

***

### Mod Compatibility
The `/track` command is not compatible with other mods that actively use the mission text at the top of the HUD.<br/>
Tracking will immediately cancel if it detects another mod updating the hud text.<br/>
Mods such as:<br/>
* [GPS and Waypoints](http://steamcommunity.com/sharedfiles/filedetails/?id=363037395) mod. Turn off the GPS information by using the `/wp position` command twice.
* [Frontier Economy (Adds money and Trade)](http://steamcommunity.com/sharedfiles/filedetails/?id=504209260) mod. Turn off their information by using the `/hud off` command.

***

### Known Issues
The common issue is, the Visual range set for the game.<br/>
Ships and stations are only dynamically generated when they are inside of the visual range which is at a default of 20km.
This significantly reduces the chances of spotting one visually or having the /scan detect it.<br/>
If you computer can handle it, then I suggest increasing the Visual range, otherwise even if you increase your antenna range to 50km, you will not detect any dynamically created ships within the 20km Visual range.<br/>

***

### Adding mods to your game
1. Go to Steam Workshop, select mods (right part of screen), subscribe to mods you want.
1. Start Space Engineers.
1. Select New Game or Load game.
1. Go to Edit Settings.
1. Click "Mods" button.
1. Double-click mods you want to have active for current world, which should add them to the list on the right.
1. Start the game!

***

# Player Guide

### Player Requirements<br/>
Pilot a ship or station with an active Radio Antenna with Broadcast On.<br/>
You cannot be a passenger.<br/>
The Radio Antenna must be under your control. Either you own it, or it is shared by your faction.<br/>
The maximum scan range is restricted by the range of your Radio Antenna. If you wish to scan further you must either increase the range of your Radio Antenna, or get a bigger Radio Antenna.<br/>

***

### Usage:
In game, press Enter to open the Chat command.<br/>
And type `/scan`, and press Enter.<br/>
Or type `/scan 5000`, and press Enter, to specify a minimum scan radius. Anything closer than the specified value will not be displayed.

***

### Chat Commands:

<b>Command: `/scan <Min Range>`</b><br/>
> Opens a new dialog with all [[scan results|Home#scan-results]] displayed.<br/>
Results will be ordered by ascending distance.<br/>
Min Range is optional.<br/>

<b>Command: `/scan2 <Min Range>`</b><br/>
> The old method of scanning.<br/>
[[Scan results|Home#scan-results]] will be displayed in the chat box on your HUD, and ordered by descending distance.<br/>
Min Range is optional.<br/>

<b>Command: `/track #<number>`</b><br/>
> Sets the objective at the top of the HUD, to track the specified exploration derelict.<br/>
When you scan for derelicts, a number on the left hand side will be provided. Simply use that number to track it.<br/>
ie, `/track #2`<br/>
If a derelict is moving, tracking an object will lead you to the last known position that you scanned at. You will need to rescan and track it again to find it's new position.<br/>
Tracking will automatically cancel when you exit the cockpit.<br/>

<b>Command: `/ignore <type>`</b><br/>
> Ignores the specified mass type. Names can be abbreviated to the first few characters.<br/>
usage: `/ignore <Unknown|Junk|Tiny|Small|Large|Huge|Enormous|Ridiculous> <On|Off>`<br/>
ie, `/ignore unkno on`<br/>
`/ignore tiny on`<br/>
`/ignore huge off`<br/>

<b>Command: `/scan3 <Min Range>`</b><br/>
> Scan results will be added to player GPS coordinates.<br/>
Results are cumulative, so old out of range results will be updated but not be removed.<br/>
New derelicts will be added to existing GPS coordinates. GPS coordinates can be removed manually from your list however.<br/>
Min Range is optional.<br/>

<b>Command: `/scanclear`</b><br/>
> Clears all GPS scan results.<br/>

***

### Scan Results<br/>
Results will be displayed in order of range, along with an estimated mass and heading.<br/>
<table>
<tr><td>
#3: Rn:300.37m, El:61.97°, Az:-156.77° : Stationary Large<br/>
#2: Rn:226.97m, El:78.01°, Az:96.01° : Stationary Large<br/>
#1: Rn:208.41m, El:-87.14°, Az:-77.19° : Drifting Junk<br/>
Scan range: 50000m : 3 derelict masses detected.<br/>
</td></tr>
</table>

Range (rn) range is displayed in meters, distance to you the player (not the antenna).<br/>
Elevation (el) is displayed in degrees. -pitch down, or +pitch up.<br/>
Azimuth (az) is displayed in degrees. -yaw left, +yaw right.<br/>

***

### Understanding Ship navigation
Azimuth and elevation are angles used to define the apparent position of an object in space, relative to a specific observation point. Usually the observer, in this case the player (and the player's crosshair).

The azimuth (az) angle is the compass bearing, relative to true north. In this case, the current direction that the player is facing. As seen from above the observer, compass bearings are measured clockwise in positive degrees from north.<br/> Azimuth angles can thus range from 0 degrees (north) through +90 (east), +/-180 (south), -90 (west).<br/>
In aeronautics to turn a craft in this direction is commonly called Yaw. Ie., to Yaw your craft left and right.

The elevation (el) angle, also called the attitude, of an observed object is determined by first finding the compass bearing on the horizon relative to true north, and then measuring the angle between that point and the object, from the reference frame of the observer. Elevation angles for objects above the horizon range from 0 (on the horizon) up to 90 degrees (at the zenith). The range of the elevation coordinate is extended downward from the horizon to -90 degrees (the nadir).<br/>
In aeronautics to turn a craft in this direction is commonly called Pitch. Ie., to Pitch your craft up and down.

![](https://github.com/midspace/Space-Engineers-Exploration-Ship-Scan-mod/blob/master/documentation/scan_mod_ship_navigation.jpg)