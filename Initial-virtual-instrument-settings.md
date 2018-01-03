For virtual instruments to be correctly controlled by MGen, some parameters should be set 

# Friedlander violin 1.5
- Unlock (enable dynamic keyswitches)
- Set vibrato style to Progressive (cannot be controlled due to instrument bug)
> CC_Name = 6:  "Transition speed lower"
> CC_Name = 8:  "Transition speed upper"
> CC_Name = 9:  "Solo intonation"
> CC_Name = 12: "Retrigger on"
> CC_Name = 13: "Shorts length control on"
> CC_Name = 15: "Release samples on"
> CC_Name = 16: "Portamento CC mode on"
> CC_Name = 17: "Portamento velocity threshold"

If you need Ensemble mode, you can also bind:
> CC_Name = 3:  "Ensemble intonation"
> CC_Name = 4:  "Ensemble L"
> CC_Name = 5:  "Ensemble R"

# Soundiron Voices of Rapture
- Change keyswitch start to C-1
- Remove all effects in FX Rack tab
- Disable "Purge unused samples (disable ksws)
CC_Name = 2: "Legato transition speed"
CC_Name = 3: "Legato on"
CC_Name = 4: "Chord auto-pan on"
CC_Name = 5: "Release samples on"
