These functions are for general purposes and don't really associate with a specific service.

## Attributes
### Essentials:SetAttribute()
**`Essentials:SetAttribute(instance: Instance, attributeName: string, attributeValue: any, debugging: boolean)`**

This function sets an attribute to any instance using the `:SetAttribute` function. Debugging is optional.
```lua
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Essentials = require(ReplicatedStorage.Modules.Essentials)

local part = Workspace.Part

Essentials:SetAttribute(part, "Cooldown", 2, false)
```
**Output (Debugging set to true)**
```txt
Essentials: Successfully set Part's attribute name to Cooldown and the attribute value to 2
```

### Essentials:GetAttribute()
**`Essentials:GetAttribute(instance: Instance, attributeName: string, debugging: boolean)`**

This function retrieves an attribute to any instance that has an attribute using the `:GetAttribute` function. Debugging is optional.
```lua
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Essentials = require(ReplicatedStorage.Modules.Essentials)

local part = Workspace.Part

Essentials:GetAttribute(part, "Cooldown")
```
**Output (Debugging set to true)**
```txt
Essentials: Successfully retrieved Part's attribute Cooldown
```