Note: currently only Forge configuration files are supported!

## Apply Patches
This is the user-side functionality of the mod. In this mode the mod will scan all directories inside the `config-override` directory in alphabetical order and copy all valid settings into the the `config` directory.

Consider the following files:
```
config/
  \- bspkrsCore.cfg
  \- LunatriusCore.cfg
  \- InGameInfoXML.cfg
config-override/
  \- my-settings
    \- LunatriusCore.cfg
    \- Schematica.cfg
```

Running the mod will result in the following changes:
```
config/
  \- bspkrsCore.cfg
  \- LunatriusCore.cfg (UPDATED)
  \- InGameInfoXML.cfg
  \- Schematica.cfg (CREATED)
```

But what has actually changed?
```ini
config/LunatriusCore.cfg (BEFORE)

# Configuration file
tweaks {
    # Replace the FML test config GUI with a working GUI.
    B:replaceInGameConfig=true
}

versioncheck {
    # Should the mod check for updates?
    B:checkForUpdates=true

    # Should the mod remind you only for new updates (once per version)?
    B:silenceKnownUpdates=false
}

----------------------------------------------------------------

config-override/my-settings/LunatriusCore.cfg (THE PATCH)

tweaks {
    B:replaceInGameConfig=false
}

versioncheck {
    B:checkForUpdates=false
}

"this is new" {
    S:approved="yes!"
}

----------------------------------------------------------------

config/LunatriusCore.cfg (AFTER)

# Configuration file
tweaks {
    # Replace the FML test config GUI with a working GUI.
    B:replaceInGameConfig=false
}

versioncheck {
    # Should the mod check for updates?
    B:checkForUpdates=false

    # Should the mod remind you only for new updates (once per version)?
    B:silenceKnownUpdates=false
}

"this is new" {
    S:approved="yes!"
}
```