# 1.19.2 version - Open Parties and Claims
mod: [Open Parties and Claims](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims)

' - open the mod UI. _Can be changed in the controls menu._

![image](https://github.com/dr3ams/Life-in-the-village-3/assets/7347489/6724ca56-891a-4c43-b00f-e1448ca57a88)

The mod is mainly configured through the main config file at _[world directory]/serverconfig/openpartiesandclaims-server.toml_, while the server isn't running. Server claim, expired claim and wilderness configs, as well as the default player config, can be edited by OPs in-game with the UI. Normal players can configure their own player config with the same UI.

To claim a chunk open a world map (M) and right-click the chunk you want to claim.

![image](https://github.com/dr3ams/Life-in-the-village-3/assets/7347489/14f96b32-1b31-416a-bf12-35631519a270)

From the dropdown menu select 'Claim Chunk'.

If playing on a server you can also forceload a chunk by clicking on already claiming chunk and choosing 'Forceload selected'

![image](https://github.com/dr3ams/Life-in-the-village-3/assets/7347489/3387ea7c-28c9-4bcd-a3c9-0880bce8ac4e)

## How to increase number of claimed chunks:
If your didn't created your world configs are located at:

_defaultconfigs/openpartiesandclaims-server.toml_

In already created worlds:

_saves/yourworld/serverconfig/openpartiesandclaims-server.toml_

The line that you need to change:

>**maxPlayerClaims = 50**

The next line is responsible for maximum chunkloaded chunks(if you need that too)

> maxPlayerClaimForceloads = 10
# 1.18.2 version - FTB Chunks
mod: [FTB Chunks](https://www.curseforge.com/minecraft/mc-mods/ftb-chunks-forge)

**The configuration file is located in** _[world directory]/serverconfig/ftbchunks.snbt_ **so if you as a server administrator want to modify values such as** _Max Claimed Chunks_ **or** _Max Force Loaded Chunks_ **you can do it there.**

**1. Create a team. Click _My team_ button located in upper left corner of your inventory screen**

**Invite your friends if needed or if you have them.**

![2022-09-23_21 41 49](https://user-images.githubusercontent.com/7347489/192035433-34926d7b-0d86-4320-bde2-5fd76604b144.png)

![2022-09-23_21 41 54](https://user-images.githubusercontent.com/7347489/192035462-495f555b-5bcc-4e32-87aa-784c6e6384ee.png)

![2022-09-23_21 41 58](https://user-images.githubusercontent.com/7347489/192035477-502b5b2f-4f05-4fda-ab80-bd38c36b0fa6.png)

**2. Click _FTB Chunks_ button located in upper left corner of your inventory screen**

![2022-09-23_21 41 22](https://user-images.githubusercontent.com/7347489/192035564-81f89c37-a4b4-4659-8115-95b8ef34f00f.png)

Right-click anywhere in map to create a waypoint.

Right-click on waypoints and death points to edit or delete them

**3. Click on _Claimed Chunks_ button.**

![2022-09-23_21 42 24](https://user-images.githubusercontent.com/7347489/192035889-ab333850-a0de-4177-bf1c-96cb684b63a4.png)

**Left-click on map to select chunks that will belong to you, or right-click to deselect(unclaim)**

![2022-09-23_21 42 50](https://user-images.githubusercontent.com/7347489/192035973-3e8e6fb6-6094-432a-8959-e0665d1b753f.png)