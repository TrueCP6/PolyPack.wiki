## Downloading From Releases
1. Download the server pack and resource pack zip files from the [releases page](https://github.com/TrueCP6/PolyPack/releases)
1. Copy and paste the resource pack into the `resourcepack` folder of your Minecraft directory
1. Extract the server pack zip and run `initial-setup.bat` (Windows) or `initial-setup.sh` (Linux, MacOS) depending on your operating system
1. Once the window has closed or the file has finished executing run `start.bat` or `start.sh` depending on your operating system
1. Enable the resource pack in your Minecraft client
1. Configure it like you would any other server or connect to it immediately on your PC by joining the ip `localhost` in your Minecraft client

## Updating
1. Make a backup of your preexisting server folder
1. Download the latest server pack and resource pack from [releases](https://github.com/TrueCP6/PolyPack/releases)
1. Replace the old resource pack in your `resourcepacks` folder with the new one you just downloaded
1. Copy and paste the extracted contents of the server pack into the preexisting server folder and say yes if it asks you to replace files with the same name
1. Run `initial-setup.bat` or `initial-setup.sh` and wait for it to complete
1. Some of your config options may be reset so set these back to their original values by referencing your backup
1. Use the server like you did before

## Cloning
1. Clone the repository, extract the zip and run `initial-setup.bat` or `initial-setup.sh`
1. Once the script is finished executing run `start.bat` or `start.sh`
1. Once the server is finished loading run `polymc generate resources` and wait for it to generate
1. Copy the new `resources` resource pack from the server directory into your client's `resourcepacks` folder and enable it
1. Join the server