Welcome to the Roblox Essentials wiki! This wiki will provide you with all the necessary information you need about using Essentials. This includes all the functions, parameters, how to get started, updates, guides, and more!

### How To Install Essentials
To use Essentials, the first thing you'd want to do is grab the latest release of Essentials on either [GitHub](https://github.com/MafuSaku/roblox-essentials/releases/latest) or the [Roblox CreatorMarketplace](https://create.roblox.com/marketplace/asset/14063644500/Essentials-Module).

Then you'd want to download [Roblox Studio](https://setup.rbxcdn.com/RobloxStudioLauncherBeta.exe) and open it if you haven't already.

When the first 2 steps are done, open your experience or a baseplate from the [selected templates](https://www.roblox.com/places/create) to begin.

Once the experience is opened in Studio, if you downloaded the file, drag and drop the `.rbxm` file inside of Studio and drag it over to `ReplicatedStorage`. If you got the model from the Creator Marketplace, head over to the **View** tab and enable the **Toolbox**, then press on the inventory section (2nd one) and select Essentials before also dragging it into `ReplicatedStorage`.

### How To Use Essentials
In order to use Essentials, you'd first want to know which function you'd want and what's appropriate for it. If it's used on the Server, head into a Server Script and require Essentials from ReplicatedStorage. If it's used on the client, head into a Local Script and also require Essentials from ReplicatedStorage.

**Requiring**

To require Essentials for use, use the following code:
```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Essentials = require(path.to.Essentials)

Essentials:Function(paramater)
Essentials.Function(parameter)
```

### Resources
[Introduction to Roblox Studio](https://create.roblox.com/docs/tutorials/first-experience)

[Toolbox](https://create.roblox.com/docs/projects/assets/toolbox)

[ReplicatedStorage](https://create.roblox.com/docs/reference/engine/classes/ReplicatedStorage)

[Scripts](https://create.roblox.com/docs/scripting/scripts)
