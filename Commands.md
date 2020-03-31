# Below, each command that currently exists in the plugin is identified one by one:
***
# General Commands
**/hyperdrive help <page>**  
`Opens a help page or the main page, if the page is not defined.`

**/warps**  
`Opens the warp list menu. The list menu is the initial Graphical User Interface (GUI) used as a form of HUB for general plugin usage.`

**/warps <warp>**  
`Attempts to teleport the player to the defined warp. This will only allow teleportation to warps that the player has access to.`

**/warps assistants <warp>**  
`Displays all assistant players attached to the warp. Access to the command will vary based on the player's access to the warp.`

**/warps list <warp>**  
`Displays all listed players attached to the warp. Access to the command will vary based on the player's access to the warp. The player list is used in various features throughout the plugin such as a whitelist or blacklist.`

**/warps create <warp>**
`Creates a warp with the defined name at the player's exact location, if the name is not already taken by another warp.`

**/warps delete <warp>**
`Deletes the warp with the defined name, if it exists.`

# Admin Commands
**/hyperdrive reload**  
`Re-loads all packets, tasks, warps, and configurations.`

**/hyperdrive info**  
`Displays information about the current build of the plugin.`

**/hyperdrive updateip <initial-ip> <new-ip>**  
`Sets all IP Addresses of warps with the initial server ip to the new IP Address, Use 'current' for current server IP. This command should be used if the warp was created on a server that has switch IPs since its creation.`

**/warps <warp> <player>**  
`Attempts to teleport the defined player to the defined warp. This has no restrictions and will act as a form of force.`

**/tp <player>**
`Teleports the sender (player) to the defined player. Will not allow users to teleport if the defined player has toggled teleportation.`