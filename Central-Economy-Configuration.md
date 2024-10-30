Types control how much of each item spawns, and where.

[FOG Central Economy Files](https://github.com/AJfortyfive/FOG_MOD/archive/refs/heads/main.zip)

To set up the FOG_CE folder and update the cfgeconomycore.xml on your server, follow these steps:

## Download and Extract Files
First, download the files provided above. Locate the FOG_CE folder inside the downloaded content.

## Copy FOG_CE to Server Directory
Using an FTP client or direct access, navigate to your server's mpmissions directory.
Go to the specific mission directory, typically located at /mpmissions/map.name/.
Copy the entire FOG_CE folder into this directory.

## Update cfgeconomycore.xml
Open the provided cfgeconomycore.xml file and locate the FOG_CE section.
Copy the FOG_CE part of the template.
Open the cfgeconomycore.xml on your server and paste the FOG_CE configuration into the appropriate section, merging it with the existing settings.

## Modify types.xml and spawnabletypes.xml
Open the types.xml and spawnabletypes.xml files in the FOG_CE folder on your server.
Adjust these files according to your server’s specific loot, spawn, and balance preferences.
Validate the files with an XML Validator.

## Save Changes and Restart the Server
After making the updates, save the files, and restart the server to apply the new configurations. Note that servers that don't wipe after Central Economy changes will need time to cycle out the loot. this can take days or weeks depending on player count/how active the server is. 

