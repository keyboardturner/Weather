[Full Changelog & Previous Releases](https://github.com/keyboardturner/Weather/releases)

# 0.1.2

12.1.7 toc update

# 0.1.1a

Fixed critical bug that prevented the whole addon from doing things apparently or something

# 0.1.1

Added Forever compatibility adjustments:
 - A new set of prebaked 50% volume sound files were added for indoor ambience and accessory effects. This will also increase the installed file size unfortunately. Because Blizzard has not added any encounter event data, this also means that I can't add volume sliders to the Forever version for the time being.
 - Added a hidden "force playback" dropdown menu in the right click functionality of the settings UI portrait button. This is mostly meant as a debug option, but it can also be used to force some of the various sound playback options

# 0.1.0

Migrating from LibForecast to use new C_Weather API

Addition of C_Weather additionally now allows for WoW Forever testing. There are some known issues:
 - Integrated Diel option doesn't currently have artwork for each weather type
 - Indoor ambience can't play due to a lack of Encounter data, the solution may be to remove the volume slider for this option (Forever-specific) unfortunately, waiting to see if this will be the case at release
 - Firestorm (a brief spell that occurs in the Windrunner Spire dungeon) is untested in the new update

12.1.5 toc update

# 0.0.9

Provide fake Clear weather indication upon login for the Forecast icon. Does not count toward actual data collected.
 - Until Blizzard fixes the issue weather data is no longer available upon login. Of note in game there are weathers in various locations which are also broken such as Gilneas' 24/7 rain being entirely absent

# 0.0.8

Regenerated weather data for 12.1.0

12.1.0 toc update

# 0.0.7b

Re-adjusted a screen efect layer catstrophe (ok for real this time it should be lower maybe?)

# 0.0.7a

Adjusted a tiny screen effect layer catastrophe (it should maybe hopefully be lower than nameplates now and not just randomly?)

# 0.0.7

12.0.7 toc update

# 0.0.6

Added option to toggle accessory reminders per instance type
 - by default reminders will be hidden in dungeon, raid, scenario/delve, battleground, and arena. Housing remains enabled

Adjusted the search to include the header for an associated option (and incidentally allowing searching a header to show only those associated options)

Small fix to update toy textures in the toybox when casting a spell

# 0.0.5a

Made option to toggle action button replacer thingy

# 0.0.5

Dropdown menus now alphabetize the accessory items

Reminder button now allows dragging the icon onto the action bars

Toys that are placed on the default action buttons are now given unique icons associated with the reminders instead of their default icons

Slightly better checking on if a toy is learned and don't include it in the reminder dropdown / random accessory option

# 0.0.4

The weather type "Firestorm" is now fully supported. If you ever encounter this, make sure to report where you found it, as it seems particularly elusive. It will be classified differently, similar to Rain, Clear, Snow, and Sandstorm.
 - The addon now supports changing record IDs as weather types. This is mostly a back-end compatibility issue, but blizz seem to like to use these during cutscenes(?)

# 0.0.3a

Reminders now hide upon entering combat (oops)

# 0.0.3

Added option to toggle the regional and local weathers in the minimap forecast button

Added option to choose weather intensity style in the chat message as either a percentage or decimal scale

Added volume sliders to Indoor Weather Ambience, Accessories Ambience, Spells Ambience, and Falling / Skyriding Ambience
 - These were previously playing in the "UI SFX" channel while copying the ambience volume value - they should now all be in the Ambience channel by default (much like rain in game) and no longer scaling with the SFX channel
 - The base volume of these sound files are now boosted, but the default volumes are kept low. This should additionally help accomodate odd disparities between combined volume sliders without raising the base volume

Modified the collector panel:
 - Changed the expand/collapse buttons of sub-headers to be less prominent compared to the main headers
 - Added a totalled regional weather section at the top of the subzone list similar to the icon buttons

Adjusted the reminders to pause if all parasols are on cooldown

# 0.0.2a

Minimap forecast icon & almanac now ignore "unknown" weather encounters

Added "secret" Ctrl+Shift+Right Click to delete subzone data

Modified the "Clear" sun icon to be slightly more stylized to indicate it is in fact a sun and not a circular cheese wheel or dinner plate

# 0.0.2

Added options to hide Screen Effects in certain instance types

Added search filter to the Almanac to allow searching by zone, subzone, and weather type

# 0.0.1

Release version:

Added the following features:
 - Indoor Ambience
   - Includes options for Rain, Snow, and Sandstorm
 - Weather Toy Accessory Reminders
   - Includes options for rain-patter ambience sounds, tracking specififc accessories, reminders, reminder sounds+volume, "In Character" (trp3), and specific barrier spells
 - Movement Sounds
   - Includes options for toggling falling or skyriding sounds
 - Screen Effects
   - Includes options for Rain, Snow, and Sandstorm, and a slider for opacity
 - Time of Day Icon
   - Includes options for icon size and distance from minimap
 - Weather Collector Almanac