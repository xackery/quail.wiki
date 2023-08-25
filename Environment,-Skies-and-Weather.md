This document covers where to look to modify skies and the environment for zones in EverQuest.

Skies behave differently based on the type of zone pfs. 3 Sections are defined: Universal Skies (applied to both types of zones), EQG Skies, and S3D skies.

## Universal Skies
in zones database there are fields: (TODO: link https://docs.eqemu.io/schema/zone/zone/)
- sky: Sky type the client will present as the backdrop 
- minclip: minimum clipping distance that can be set by client
- maxclip: maximum clipping distance that can be set by a client
- fog_minclip: minimum distance fog will render
- fog_maxclip: maximum distance fog renders
- fog_blue: 0 to 255, RGB color of fog 
- fog_red: 0 to 255, RGB color of fog
- fog_green: 0 to 255, RGB color of fog
- skylock: makes pop skies look correct on older clients (verify?)

sky.ini has fields that impact skies

Resources/sky has textures used in skies (TODO: how are they linked?)
Resources/sky/sky.ini has definitions for per-zone sky data
Resources/sky/weather.ini contains definitions for skies
sky.txt will tell you debugging info when modifying Resources/sky

Resources/precipitation has textures used for rain (TODO: how to refer?)


## EQG Skies



## S3D Skies