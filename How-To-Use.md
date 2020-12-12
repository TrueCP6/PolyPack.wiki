## Joining A PolyPack Server
1. Join the server IP like you would any another
1. Accept the server resource pack

## Setting Up Server Downloaded From Releases Page
1. Download the latest server pack from the [releases page](https://github.com/TrueCP6/PolyPack/releases) and extract it
1. Run `update-server.bat` (Windows) or `update-server.sh` (Linux, MacOS) depending on your operating system
1. Once the window has closed or the file has finished executing run `start-server.bat` or `start-server.sh` depending on your operating system
1. Configure it like you would any other server

## Updating Server
1. Make a backup of your preexisting server folder
1. Run `update-server.bat` or `update-server.sh` and wait for it to complete
1. Run `start-server.bat` or `start-server.sh`
1. If you recieve an error containing `requires minecraft` run `update-server.bat` or `update-server.sh` again
1. Some of your config options may be reset so set these back to their original values by referencing your backup

## Cloning
PolyPack uses [packwiz](https://github.com/comp500/packwiz) to ease modpack development
1. Clone the repository and extract it extract the zip
1. Copy `packwiz/update-server.bat` and `packwiz/update-server.sh` to another directory
1. Change the URI path argument in these files to the URI path of `packwiz/pack.toml` e.g. `java -jar packwiz-installer-bootstrap.jar -g -s server file:///C:/Users/truec/Google%20Drive/Games/Minecraft/PolyPack/packwiz/pack.toml` (remember to double up `%`s in `.bat` files)
1. Run `update-server.bat` or `update-server.sh` and wait for it to complete
1. Run `start-server.bat` or `start-server.sh` and wait for the server to finish loading
1. Run `polymc generate resources` in the server window and wait for it to generate
1. Copy the new `resources` resource pack from the server directory into your client's `resourcepacks` folder and enable it
1. Join the server and do not accept the server resource pack