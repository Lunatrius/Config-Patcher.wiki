Welcome to the Config Patcher wiki!

## What is it?
Config Patcher is a modification (mod) for Minecraft. It allows you to override default (modpack) configs with your custom/favorite settings.

> Note: currently only Forge configuration files are supported!

### Example
config-override/my-settings/AppliedEnergistics2/AppliedEnergistics2.cfg
```ini
# Configuration file

client {
    # Original: AE
    S:PowerUnit=RF

    # Original: AUTOSEARCH
    S:SEARCH_MODE=NEI_MANUAL_SEARCH
}
```