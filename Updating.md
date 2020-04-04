# Update CTB's Utility Modpack (for users)

- Follow the install instructions for the new desired version
- Run the new instance once
- Right-click on the old instance, click "Minecraft Folder"
- Copy `options` and `servers.dat` (if present). You may also copy the `config` folder for mod configs
- Right-click on the new instance, click "Minecraft Folder"
- Paste the copied files here

# Creating a new release (for developers)

To update CTB's Utility Modpack to the latest version:

## Minecraft
- Right-click on pack in MultiMC, click "Edit Instance"
- Under version, click on Minecraft, Intemediary Mappings, and Fabric Loader and click "Change Version"

## Mods
- For each mod, update the `.jar` in the `mods` directory

## Publishing
- Push to GitHub, wait for CI to give you the artifact
- Create a release, add artifact to release