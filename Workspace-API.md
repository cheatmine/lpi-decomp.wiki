# Info
This is an API used for actions inside GUIs from Workspace. These include: DJSurfaceGui, GearPanel, TextGenerator.
Usage:
```lua
local WorkspaceAPI = game:GetService("ReplicatedStorage").WorkspaceAPI
```

# Arguments
## PlaySound
```lua
WorkspaceAPI:FireServer("PlaySound", sound: string)
```
Plays a sound specified in 2nd argument. The sound has to be approved for marketplace to be available ingame.
Example:
```lua
-- It's raining tacos!
WorkspaceAPI:FireServer("PlaySound", "63827564")
```

## StopSound
```lua
WorkspaceAPI:FireServer("PlaySound")
```
Stops any playing sounds from PlaySound function.

## SetGear
```lua
WorkspaceAPI:FireServer("SetGear", gearId: string)
```
Imports a gear in the Custom Gear board. A gear has to be uploaded by Roblox for it to be usable.

## GenerateText
```lua
WorkspaceAPI:FireServer("GenerateText", text: string, color: Color3, transparency: number)
```
Generates a part with TextBox containing following text.