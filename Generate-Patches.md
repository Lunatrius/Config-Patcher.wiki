Patch generation is the second part of the mod. There are two ways to generate the patch files.

```ini
# Configuration file
patcher {
    # Generate patch files on startup.
    B:generate=true

    # Apply patch files on startup.
    B:patch=false

    # Apply patch files on startup once.
    B:patchOnce=false
}
```

1. Save the above configuration file to `config/ConfigPatcher.cfg`.

  1. (MODPACK CREATOR) Run Minecraft, let it fully load and quit it. This will copy all the default config files to `config-base`.
  2. (MODPACK USER) Extract the contents of the modpack `config` directory into `config-base`.

2. Make changes to the config files inside the `config` directory.
3. Run Minecraft to generate the patches (they are saved to `config-override/auto-generated/`).
4. Repeat steps 2~4 until you're done with your tweaking.
5. Delete `config/ConfigPatcher.cfg` to put the mod back into patching mode.

