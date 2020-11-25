## Joining A PolyPack Server
1. Download the latest version of the resource pack from [releases](https://github.com/TrueCP6/PolyPack/releases)
1. [Install and enable](https://minecraft.gamepedia.com/Tutorials/Loading_a_resource_pack) the resource pack
1. Join the server IP like you would any another

## Setting Up Server Downloaded From Releases Page
1. Download the latest server pack from the [releases page](https://github.com/TrueCP6/PolyPack/releases) and extract it
1. Run `initial-setup.bat` (Windows) or `initial-setup.sh` (Linux, MacOS) depending on your operating system
1. Once the window has closed or the file has finished executing run `start.bat` or `start.sh` depending on your operating system
1. Configure it like you would any other server

## Updating Server
1. Make a backup of your preexisting server folder
1. Download the latest server pack from [releases](https://github.com/TrueCP6/PolyPack/releases)
1. Copy and paste the extracted contents of the server pack into the preexisting server folder and say yes if it asks you to replace files with the same name
1. Run `initial-setup.bat` or `initial-setup.sh` and wait for it to complete
1. Some of your config options may be reset so set these back to their original values by referencing your backup
1. Get the members of the server to repeat the above joining steps

## Cloning
1. Clone the repository, extract the zip and run `initial-setup.bat` or `initial-setup.sh`
1. Once the script is finished executing run `start.bat` or `start.sh`
1. Once the server is finished loading run `polymc generate resources` and wait for it to generate
1. Copy the new `resources` resource pack from the server directory into your client's `resourcepacks` folder and enable it
1. Join the server